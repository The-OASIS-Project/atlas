# Memory Import, Export and Replace

**Status:** shipped December 2026, in five dawn pull requests: #187 (upload pipeline, merge rule,
version 1 and text import; merged 2026-12-09), #194 (the import split by job and an insert helper
per memory type, no behaviour change; 2026-12-11), #199 (version 2 read in full; 2026-12-13), #201
(version 2 export as a download; 2026-12-14) and #204 (Replace, the saved copy, put back;
2026-12-15). Schema v119 (a one-time repair of stale `normalized_hash` values, #187); nothing after
it needed a migration. Follow-up: #209 (an index on the facts' subject key, which halved a Replace's
hold when another user's memory shares the tables; memory text logged by id and size only).

This is the design record: why it is built the way it is, what was measured, and what was tried and
dropped. What the code does today, field by field, is in the dawn repository and is not repeated
here:

- `docs/WEBSOCKET_PROTOCOL.md`: "Exporting memories", "Importing memories", "Replacing memory",
  "The version 2 file", the `memory_import` push and the `memory_restore` / `memory_replace` flags.
- `docs/arch/subsystems/memory.md`, "Memory Import / Export": every rule, as built.
- `ARCHITECTURE.md`: the "Memory import" thread and the auth_db lock's one long hold.

---

## 1. What exists

A user can **export** their memory as a download (`GET /api/memory/export?format=json|text`). The
JSON form is DAWN's complete memory file, version 2: every entity (alias rows as their own rows),
every fact with its history, preferences, summaries, relations (open and closed) and contacts. The
text form (`# My Memories`) is a list of current facts and preferences that another assistant can
read.

A user can **import** a file or pasted text (`POST /api/memory/import`, up to 32 MiB). It reads
DAWN JSON version 1 (facts and preferences) and version 2 (everything), DAWN's own text export, and
a pasted list from anywhere. An import adds what is missing and changes nothing stored. The
dialog previews every import first; the preview runs the same code and writes nothing, and its
counts are what the import then does.

A user can **Replace** their memory with a version 2 file. In one hold of the database lock and one
transaction, what is there is read into a copy, deleted, and the file's rows written. The copy is
kept on the server for 7 days (`<data_dir>/memory-exports/saved-u<id>.json`), can be downloaded,
and can be **put back**, which restores the store row for row. A put back is itself a Replace and
keeps a copy of its own, so it is undone the same way.

Terms used below:

- **fold**: `memory_text_fold`, a fact's text with ASCII case, runs of spacing and trailing full
  stops folded. Facts match on it.
- **keeper**: the fact a superseded (history) fact points at with `superseded_by`.
- **alias class**: an entity and the entities linked to it as aliases (`canonical_id`).
- **one-at-a-time relation**: a relation that holds one value at a time
  (`memory_db_relation_is_one_at_a_time`: married to, born in, born on, favourite colour, favourite
  food, primary language).
- **the switch**: `as_in_file`, "this is my own DAWN backup" (section 3).
- **the developer's store**: the one real store the work was checked against, about 16,000 rows
  (about 6,300 facts, 900 preferences, 900 entities, 7,900 relations, 450 summaries). Only counts and
  shapes of it are recorded here, never its content.

## 2. The merge rule

One rule for every import: **add what is missing, never change what is stored, and importing the
same file twice adds nothing.** Before #187 an import replaced current preferences with an older
file's values while the preview called them new, and brought back facts the user had forgotten
since the file was made.

What each part buys, and what it costs:

| Part | Why | Cost |
|---|---|---|
| Add what's missing | An import can't damage a store. A restore after a mistake is Replace's job, not the merge's. | An older file can't revert a value that changed. A preference with another value keeps the current one; both values are listed (`kept_current`). A fact found only among superseded rows is listed with the value that replaced it, not added again. |
| Change nothing stored | Matches never bump counters or confidence. The old write paths (`memory_db_pref_upsert`, the entity and relation upserts) add to `reinforcement_count` or `mention_count` on a conflict, so a second import inflated them. The import got insert-if-missing helpers (`ON CONFLICT DO NOTHING`) beside each create (#194). | The one exception, kept on purpose: a pasted line that matches a fact exactly marks it unsourced (the user is stating it now). |
| Same file twice adds nothing | Restores and retries are safe; a stopped import is finished by importing the file again, so there is no resume machinery. | Every kind needs a key that makes its second import "known": the table in section 5. Two kinds had none in the store (closed relations, history), and both needed rules of their own. |
| Preview equals commit | The daemon keeps no state between preview and commit (the client posts the same body again), so the preview must decide every row exactly as the commit will. | Every decision that depends on a row the commit writes earlier has to be made in memory first: repeats within the file are decided by their first occurrence; a pasted line that near-duplicates an earlier line is decided by it before any lookup; a preview gives each row it would add a negative local id, which matches nothing stored; it predicts which added entities will end up unused. This is most of `memory_import_plan.c` (about 950 lines). |

**No near-duplicate matching for DAWN files.** Pasted text keeps the old check (same normalized
hash, or Jaccard ≥ 0.7 against the closest LIKE candidates), with each skipped line listed beside
what it matched. DAWN's own files match on exact fold only: "X lives in city A" and "X lives in city
B" can score above 0.7, so a near-duplicate rule would drop a changed value silently.

**Forget records and the file's date.** A fact the user forgot after the file was made is skipped
and listed; the preview's "Import these too" switch (`forgotten=1`) imports it and deletes its
forget records in the same transaction. The file's `exported_at` decides which records apply,
because a record outlives the fact being taught again: an older forget doesn't speak for a file
made after it. Pasted text and files without a date are checked against every record. A fact at the
old export's 511-byte cut is checked against forget records by prefix, so a long fact forgotten
since an old export doesn't come back.

**Chunks, for adding.** An add writes in chunks of 500 rows (50 for pasted text, whose
near-duplicate check scans the user's facts per line, measured at about 2.6 ms a line at 17,500
facts on the Orin). Each chunk is matched and written in one hold of the database lock and one
transaction, so no plan goes stale between match and insert; stems are made before the lock; there
is a 5 ms pause between chunks. A commit holds the user's extraction for its whole run. On the
developer's store, after Forget Everything, importing an export of about 7,000 facts and preferences
took about 5 s (#187).

Rejected for the upload: raising the WebSocket reassembly cap (8 MiB, and a message past it is
dropped with no reply); a chunked WebSocket protocol (HTTP upload already exists); an HTTP response
held open until the worker finishes (no libwebsockets pattern for it); one transaction for an add
(holds the shared database for seconds on every add); JSON Lines or a streaming parser (json-c needs
about five times the file, about 160 MB at the cap, which is acceptable); a `dawn.toml` cap; progress
frames and cancel (a few seconds at this size).

## 3. Trust

**The version decides what can be read; the switch decides whether it is trusted.** These were one
decision in the first design ("version 2 files keep confidence and origin") and were split before any
of it was built.

Without the switch, a file is outside text: confidence is capped at 0.8 (it can lower a row's,
never raise it), facts get origin "imported", and a row the injection filter flags is stored tagged
`OUTSIDE_DOCUMENT`, counted and listed. Tagged, not refused: refusing loses the row, while the tag
keeps it out of the USER MEMORY block and lets the user see it. Text bounds (2,047 bytes for a fact
from a file, 511 for a pasted line, and bounds for every other field) limit what an outside file can
add.

Applied to a restore, those rules damage the user's own memory. On the developer's store about four
facts in five have a confidence above 0.8, so a restore would lower most of them; every fact would
be relabelled "imported"; and about sixty of the developer's own rows trip the filter's patterns
(ordinary notes about one's own accounts and tools do), so they would come back marked as outside
text. With the switch, a JSON file's confidence (clamped to [0, 1]) and fact origin (a note's origin
becomes "imported": glosses aren't exported) are kept as written, a filter hit is listed without
re-tagging the row, and texts are kept whole. A file's own `outside` tag is kept either way
(UNKNOWN when it gives none), so a tainted one stays tainted. Replace
turns the switch on by default; adding leaves it off.

**Why the switch is safe** under the project's prompt-injection rule (block in code only where
outside text meets a silent or irreversible effect that no human sees summarised by DAWN first): an
attack needs a hostile file, the user turning the switch on (or choosing Replace) with it, and the
user ignoring the flagged rows listed in the preview. That is more than one unlikely condition.
Rejected: a per-row "these are mine" confirmation (a click on every restore), a per-install MAC on
exported rows (fails on a new machine), and a "vouch afterwards" column (dozens of clicks and a new
column).

**The daemon decides whether the switch applies, not the dialog.** The switch is only safe when
every row it vouches for can be shown. The first build hid the switch when a file had more flagged
rows than the report lists (`MEMORY_IMPORT_LIST_MAX`, 100), but an import that asked for it still
kept the file's tags for all of them: the gate was in the client. Now `memory_import_run` counts the
flagged rows as soon as the file is parsed, before anything is matched (so the count doesn't depend
on the forgotten switch), and past the limit parses the file again untrusted, for a preview and an
import alike. The report's `as_in_file` is the switch as applied, and the dialog imports with the
values its preview echoed (60267959).

**Texts whole for the user's own backup.** Extraction and the consolidator store what the model
wrote, at any length, so the store can hold a fact, summary, preference, relation value or entity
name longer than the import's bounds for outside files. Cutting them on a restore lost data, and a
cut preference category came back as a second preference (31ef2cda). A file read with the switch
applied keeps every text whole (`memory_import_file_bound`).

**The file's "you".** A version 2 file marks the user's own entity (`is_user_self`). It is applied
only with the switch: a file from someone else would join their "me" to this store's. With it, the
file's self maps to the store's self whatever its name (listed when the names differ), or promotes
the non-alias entity of its name when the store has none, or is inserted as self. Without it, it is
an ordinary entity, and the report says the mark wasn't applied.

**What acts later is listed.** Every new preference is listed (an untagged one goes into every
conversation), every new summary, every new contact (contacts drive phone and SMS sends, those on
entities already in the store first), and every new relation on an entity already in the store
(`existing_links`). Every preview of a DAWN file (JSON or the text export) says that a memory file does not carry the profile, settings, notes or conversations.

**The saved copy is trusted whatever it holds.** The daemon wrote it and reads it from its own
directory; no client sends it. So a put back applies the switch even past the 100-row limit.

## 4. The version 2 file

The format is in `docs/WEBSOCKET_PROTOCOL.md`, "The version 2 file". The decisions behind it:

**Storage-level rows.** Relations, facts and contacts sit on alias rows in the store, not only on
the canonical row of a class. Version 1 exported entities class-merged: an alias's relations filed
under its canonical, `mention_count` summed over the group and `first_seen` the group's earliest, and
alias rows listed as separate entities with no link back. Re-imported, that inflated counts and lost
which row a relation was on. Version 2 writes each entity row with its own counts and an `alias_of`
reference, and every reference names the row the store uses.

**In-file ids.** Facts and entities carry `id`, the row's id in the store that wrote the file. It
means something only inside the file: every reference (`subject`, `object`, `alias_of`,
`superseded_by`, `merged_from`, `fact`, `closed_by`, `merged_from_fact`, `entity`) names a row of
the same file, and the import turns them into row pointers. Every id the import writes is the local
id of a row it matched under the user or inserted. This matters because the insert helpers don't
check that the ids they are given belong to the user; a test gives another user rows with the same
numbers and a colliding name. An entity's canonical name is recomputed from its name, never read from
the file; the export test asserts that the recomputed name equals the stored one for every seeded
entity.

**What is left out, and why.**

| Left out | Why |
|---|---|
| Note glosses | Their notes make them. After every completed commit the WebUI worker calls `document_note_glosses_rebuild` (moved beside the notes, `src/tools/document_note_glosses.c`, since memory is Layer 2 and can't list notes), which also tags each gloss with its note's own source (the admin loop it replaced tagged all of them "own"). |
| Expired facts, and expired history | The nightly prune removes them and an import skips them. |
| History whose keeper isn't exported | It can't be attached; the export settles this after reading, with the lock released. |
| Summaries past `summary_retention_days` | The nightly prune removes them and an import counts them `too_old`. |
| Forget records | They are this install's record of the user's decisions, and they hold the forgotten text: exporting them carries what was forgotten out of the store. |
| Embeddings, hashes, keyword stems, `category` | Derived. |
| Provenance, source conversations, access and citation statistics, alias audit rows, merge proposals, consolidation batches | Local to this install's conversations and history. |
| Entity photos | Local image ids. The saved copy alone carries them (section 7). |

A reference to a row that is not in the file (an expired fact, a note gloss, a dangling id) is
written as absent, so the import never has to guess.

**Written by hand.** The JSON is written into an output buffer, one row per line, not built as a
json-c tree. Two reasons. A tree of this size is tens of MB of small allocations, on the WebSocket
service thread (section 6). And a second export of an unchanged store must be byte-identical apart
from `exported_at`, which needs control over number formatting: a confidence is stored as a double
(the nightly decay leaves a product), the store's readers hold it as a float, and a restored float
printed by default formatting gave different digits. The writer casts to float and prints the
fewest digits (6 to 9) that bring that float back ("0.95", not 0.949999988079071). It always writes
a full stop as the decimal point, whatever the process's locale: under a decimal-comma locale the
first build wrote invalid JSON (31ef2cda). At the time the terminal UI took the user's whole locale
at start-up; since #206 it takes only `LC_CTYPE`, so the numeric locale stays "C", and the writer
still replaces the locale's decimal point. Version 1's field names are kept
(`fact_text`) so the parsers share code.

**The column test.** The export is a fixed set of SELECTs, so a column a migration adds is silently
missing from every backup until someone notices: the same failure as a setting the config writer
doesn't emit. `test_every_column_is_classified` walks `PRAGMA table_info` over the six tables and
fails, naming the column, on any column not classified as exported, derived or local.

**No build writes a version it can't read.** The import's maximum version stayed 1 until the
version 2 import landed whole (#199, every kind in one pull request); the export to version 2 came
after (#201). A file with a newer version is refused.

**Size.** On a synthetic store of the developer's size the file is about 4.2 MB. A store larger than
an import reads (32 MiB or 200,000 rows) still exports whole, with a warning in the log.

## 5. Import: the hard cases

What makes the second import of the same file "known", per kind:

| Kind | Key |
|---|---|
| Entity | Canonical name (unique per user) |
| Current fact | Fold, over the user's facts (a note gloss with the same fold makes the row known and is never changed) |
| History fact | Fold and the keeper's local id |
| `merged_from` link | Made only for rows this run added |
| Preference | Category (unique per user) |
| Summary | `created_at` and text (as given, or as bounded) |
| Open relation | The store's unique open-row index |
| Closed relation | The count rule (below) |
| Contact | Entity, field type and lowercased value |
| Alias link | Made only for entities this run added |
| The user's own entity | Maps to the store's own |

The import is applied kind by kind: entities, their alias links, facts (keepers first), the facts'
merge links, preferences, summaries, relations, contacts; then, on a commit, the entities it added
that nothing names are removed.

**History, and a value changed back.** A history row comes in only under its keeper and is keyed
on (fold, keeper). A row whose keeper didn't resolve (forgotten, expired, invalid, failed, or a note
gloss) is `detached`. A history row whose text is also a current fact of the file is that fact
(`known`), so a duplicate that was merged into another doesn't come back as a second row. The store
does, however, hold a superseded row whose text equals its own chain's current fact: every duplicate
check looks at current facts only, and supersede doesn't compare texts, so a value that changed and
changed back (A, B, A) leaves one. The first version-2 import counted that row as known and lost the
value's first step; the round-trip test found it. The twin rule now skips the head of the row's own
chain (d3570098). A chain deeper than the store's own walk limit (`MEMORY_CHAIN_DEPTH_MAX`) is
invalid.

**Closed relations and the count rule.** The store's unique index covers open relations only
(`WHERE valid_to IS NULL`); closed rows have no uniqueness, and the developer's store has several
dozen groups of closed relations identical in every key column, `valid_from` included. A key match
can't make a re-import add nothing, so: sort the file's relation rows by local key (subject,
relation, object or literal, plus `valid_from` and `valid_to` for closed rows) and give each its
ordinal among equal keys in file order. Row *i* of a key is known when the store already holds more
than *i* copies of it. In a commit the store's count before row *i* is max(P, *i*), where P is the
count before the import, so row *i* is known exactly when P > *i*, in a preview and a commit alike;
a second import sees P equal to the file's count, so every row is known.

**One-at-a-time relations.** An open one-at-a-time relation whose subject's alias class already has
an open row of it with another value is `kept_current` and listed with both values. Two such rows in
one file: the second is decided against the first file row, so a preview and its commit agree. The
cost is real: extraction can leave two open values until the consolidator closes the older one, and
a file import brings back only one of them (both listed). A put back keeps both (section 8).

**Alias links.** A link is made only for an entity this import added. An existing entity is never
re-pointed: the store's merges and splits are the user's decisions. The file's `alias_of` is
flattened one level (a target that is itself an alias goes to its own target; deeper, or a cycle,
leaves no link), because the store keeps a class one level deep: its link redirects a target that
is itself an alias to the entity that one names, and refuses a source that has aliases of its own.
Links are made through the same core the Memory panel uses (`memory_db_internal_alias_link_locked`,
extracted in #194 so it runs inside the caller's transaction), which writes an audit row with reason
"import": the panel's Split acts on that row's id, so an alias with no audit row could never be split.
In an add, a refused link is a warning; in a Replace it fails the Replace, because nothing in an
emptied store can refuse one and the preview has already said "linked".

**The user's own entity named twice.** If an earlier entity row of the file has the same canonical
name as the file's self, the self mark moves to that earliest row and the others become its repeats.
Without that, the earlier row was inserted as an ordinary entity and then promoted, and the preview
and the commit disagreed.

**Forgotten rows, by kind.** Only facts have forget records.

- A relation whose fact was forgotten is skipped as forgotten, as a forget removes the relations
  tied to the fact. So is one whose fact hangs from a forgotten fact (history under a forgotten
  keeper).
- A forgotten fact that has also expired still makes its relations forgotten. An expired fact's
  relations otherwise come in with no fact (relations don't expire in the store), so without this
  the relation came back with its link gone (#204).
- With the forgotten switch on, the fact and its relations both come in.
- Entities are imported first, so one whose every fact and relation was forgotten is left unused and
  removed at the end. Contacts follow their entity. Summaries and preferences have no forget records.

**Relations whose references didn't come in.** Subject or object unresolved: `detached`. Fact
failed: `detached`, so that importing again completes it with its link. Fact expired or invalid: the
relation comes in with no fact. `closed_by` or `merged_from_fact` unresolved: left empty; they are
not part of a relation's identity.

**Unused entities.** At the end of a commit, entities the run added that nothing names are removed,
as the store's own rule removes them. A preview predicts the same set in memory (added, not the self,
not linked as an alias, named by nothing the import adds), so its counts equal the commit's. In a
Replace an entity that will get a photo is never unused, and that is asked of the database so the
preview still matches.

## 6. Export transport

**A plain GET, built on the WebSocket service thread.** The export was a WebSocket frame. Version 2
roughly doubles it, and building and serialising several MB on the service thread costs every
client. Two designs were on the table: a plain download built inline, or a worker writing one fixed
per-user file, a push frame saying it is ready and a GET serving it. The plain download was preferred
if the build was fast enough, with the bar at 250 ms, since it needs no export id, push frame, claim
or per-user file. Measured first (synthetic store of the developer's size, file-backed database,
debug build, Jetson AGX Orin): reading the six tables in one lock hold about 36 ms; reading,
serialising and writing the 4.2 MB JSON about 87 ms; the text export about 61 ms. On the developer's
store from the WebUI: 133 ms for the JSON, 87 ms for the text. The plain GET shipped.

`EXPORT_BUILD_BUDGET_MS` (250) logs a warning when a build passes it. That warning is the trigger to
move the build to a worker; at the measured rate it falls at about 45,000 rows.

The snapshot is read in one lock hold into an arena (texts whole, not `memory_fact_t`'s 511 bytes);
which history rows stay and which references point at rows left out is settled with the lock
released, and the file is written with no lock held. It goes to a 0600 file made with `mkstemp` in
the 0700 directory `<data_dir>/memory-exports/` (named from the user id only, never from anything the
request sends), is served with `lws_serve_http_file`, and is unlinked at once: libwebsockets 4.0.20
keeps the descriptor, which the live test checks with a multi-MB download after the unlink. A sweep
of `export-*` files at WebUI start and before each export removes any a stop left behind; it never
touches the saved copies.

The client fetches the file and saves the blob rather than following a bare link, so a refusal (a lost
login, a busy store, a failed build) shows as a message instead of a broken download.

**409 while a memory job runs.** The export takes the user's memory-job slot for the length of the
build, the same slot an import, a Replace, Delete All and a conversation's forget take. Without it
an export could save a half-imported store as a backup.

## 7. Replace

### One hold, one transaction

A Replace parses and plans the file first, but for its relations and contacts, which are planned
inside the hold once the entities they name have their ids (in memory only, rolled back with the rest
when that fails, so a file that can't be read or planned changes nothing); it holds the user's
extraction, stems every fact, and then, in one hold of the database lock and one
`BEGIN IMMEDIATE` transaction owned by a session object (`memory_db_replace_begin` …
`memory_db_replace_end`, `memory_db_replace.c`): counts what is there, reads it into a snapshot,
reads the entities' photos, deletes the user's memory, writes the file's rows with no matching
against the store (`assume_empty`: only the file's own repeats, forget records, expiry and retention
decide, which is also what its preview does), gives photos back, removes unused entities, writes and
fsyncs the saved copy, and commits. Every write of the import takes the session, so no path can
leave the lock or the transaction behind. Anything that fails rolls all of it back.

The design before building set a bar: measure the hold on a synthetic store of the developer's size,
and if it passed about 5 s, fall back to a chunked design. It came in under, so the single
transaction shipped. Alternatives and why each lost:

| Alternative | Why it lost |
|---|---|
| Delete in one transaction, then import in chunks as an add does, with a pending marker holding the upload's hash and "import the same file again to finish" | A stop leaves a half-replaced store that the user must finish by hand, and the marker's rules (when to skip the pre-save, what clears the marker, what Delete All and the sweep remove) were wrong in the first draft and needed a review round to get right. Kept only as the fallback if the hold grows past budget. |
| Write the copy before taking the lock (the first design's sequence) | A write made between the copy and the delete (an extraction that slipped in, a `remember`) would be deleted and missing from the copy. The copy is read inside the same hold as the delete; `test_a_fact_stored_during_a_replace_is_never_lost` and `test_the_snapshot_is_read_inside_the_hold` (from SQLite's statement trace) pin it. |
| Write the copy after the commit | A crash between the commit and the write loses the old memory entirely. |
| Read the copy through a second database connection | Not weighed at the time. Why it would not fit: DAWN's discipline is one connection behind one mutex, and the copy must be exactly what this transaction deletes; another connection reads its own snapshot, outside that transaction. |
| `VACUUM INTO` a database file | Not weighed at the time. Why it would not fit: it copies the whole database (every user, every table), not a version 2 file a put back can import, and SQLite won't run a VACUUM inside an open transaction. |

**Replace keeps forget records and extraction marks.** Delete All marks every conversation extracted
so that what was forgotten isn't learned again. A Replace restores rather than forgets: conversations
already learned from stay marked, and any not yet learned from are still learned. Forget records are
the user's own decisions and a file carries none, so the store's stay, and one made after the file's
`exported_at` still skips its rows (`memory_db_internal_delete_user_memories_locked` with
`MEMORY_DELETE_KEEP_FORGOTTEN | MEMORY_DELETE_KEEP_MARKS`).

**The keyword index.** The facts' FTS5 index is contentless, so a row can only be deleted with the
stems it was made from. Delete All had been deleting facts and leaving their index rows behind; the
Replace test showed it. The user-wide delete now stems each fact under the lock and deletes its index
row first. A fact with no index row is skipped, and an index row that won't go (stems from an older
stemmer) is logged, not fatal: a fact with no index row had made the delete fail the whole Replace.

### The saved copy

A browser download can't be the copy: a cancelled save dialog can't be detected. The copy is kept on
the server, one per user, 0600 in the 0700 directory, as a version 2 file, removed by Delete All, by
deleting the account, and by the nightly sweep after 7 days (`MEMORY_EXPORT_SAVED_DAYS`, a constant).

The rule the protocol keeps: **at every moment the old memory is in the store or in a complete file
on disk.**

1. A random token is made and written, inside the transaction, as the user's copy mark (a
   `system_metadata` row).
2. The copy is written from the snapshot, with the token on its first line, as `saved-u<id>.json.tmp`;
   fsynced; renamed to `.json.new`; the directory fsynced. The `.new` is complete and durable before
   anything is committed.
3. COMMIT. The mark commits with the memory, or rolls back with it (and the Replace removes its
   `.new`).
4. `.new` is renamed over `saved-u<id>.json`, the directory fsynced, and the mark removed.

Before step 3 the store is intact. Between 3 and 4 the `.new` is the only copy of what was there,
and it is complete. After 4 the copy is in place. What the `.new` on disk can't say by itself is
whether step 3 happened; the mark can, because it commits in the same transaction. At WebUI start
`memory_export_saved_recover` decides every waiting file:

| Found at start | Decision |
|---|---|
| `.new` whose token is the user's committed mark | Its Replace committed: put it in place, clear the mark. |
| `.new` with another token, no token, or a malformed one | Its Replace never committed and the store is as it was: remove it, keep the older copy. A damaged file is never put over a good one. |
| `.new` or the mark can't be read | Undecided: leave both. |
| The rename fails | Leave the file and the mark. |
| `.tmp` | Half written: remove it. |

Marks are cleared only after a complete scan of the directory with nothing undecided. The first build
cleared every mark even when it couldn't read the directory, so a later start took a committed copy
for one that never committed and removed it (c22e9f66). A user's next Replace, or put back, settles a
waiting copy the same way before touching any file, and is refused if it can't (otherwise its own
`.new` would overwrite the only copy). A Replace that rolls back removes only a `.new` it wrote. A
copy larger than an import reads (32 MiB) fails the Replace: a copy that can't be put back is no undo.

### A transaction SQLite ends itself

SQLite can end a transaction on its own (an I/O error, a full disk, a trigger's ROLLBACK). Any write
after that would run in autocommit, straight into the store being replaced. The session checks
`sqlite3_get_autocommit` after each row, in the link, photo, unused-entity and forget-record writes,
and before committing; a lost transaction fails the Replace, and `memory_db_replace_end` never issues
COMMIT then. `test_a_lost_transaction_changes_nothing` pins it.

### The hold

Every database user waits while a Replace holds the lock, the WebSocket service thread included, so
other tabs and satellites get no frames for that long (a ping is answered late, never lost). Past
about 5 s clients start to give up (a client that waits 6 s for a pong would call it lost); the hold is logged and
warned past `REPLACE_HOLD_BUDGET_MS` (5000). `ARCHITECTURE.md` names it as the auth_db lock's one
long hold.

**The savepoint that was half the hold.** The first measurement (synthetic store of the developer's
size, file-backed WAL database, debug build, Orin; another thread reading the database every
millisecond): 2.9 s in all, the lock held about 2.0 s (a later run of the same benchmark gave 1.88 s: about 1.9–2.0 s before the change). The fact insert took a savepoint per fact, to
commit the fact, its keyword-index row and its source together. Inside a transaction each savepoint
makes FTS5 flush a segment, and it protected nothing there: a failed insert is undone by its own
statement, and the index and source writes that follow never undo the fact. The insert now takes a
savepoint only when there is no transaction (`sqlite3_get_autocommit`): the callers that insert alone
(extraction, `remember`, the consolidator) are unchanged. The hold fell to about 0.95 s, 1.9 s in
all. `test_a_refused_fact_leaves_nothing` pins that a refused fact leaves no row and no index row.

**Facts before entities, and the subject key's index.** Deleting an entity looks up the facts naming
it (the foreign key's `ON DELETE SET NULL`) by `subject_entity_id` alone, which the
`(user_id, subject_entity_id)` index can't serve, so each entity's delete scanned `memory_facts`.
`memory_db_internal_delete_user_memories_locked` deletes the user's facts first, which left only other
users' facts to scan. With a second user of the same size in the same tables, the first measurement
was 2.8 s in all; after the savepoint change the hold was about 1.8 s. #209 added the foreign key's
own index (`idx_memory_facts_subject_fk ON memory_facts(subject_entity_id) WHERE subject_entity_id IS
NOT NULL`, made at every start in the post-migration block, about 9 ms to build). Measured for it
(file-backed WAL database at the current schema, two users of 6,300 facts, 880 entities and 7,855
relations each, debug build, AGX Orin): the Replace hold with the second user present went from
1712 / 1800 / 1787 ms to 889 / 898 / 905 ms, and Delete All from 1242 to 428 ms; one user alone is
unchanged (about 830 ms in that run). Only a database created at schema v47 or later has that foreign key (an
older one got the column by `ALTER TABLE`, without it), so only there does the delete use the index.

**Two figures, both true.** The benchmark (synthetic store of about 16,500 rows, debug build) holds
the lock about 0.95 s ("about 1 s"); `memory.md` and `ARCHITECTURE.md` give both figures. On a real
store of about 16,400 rows (the developer's; the branch's build from the WebUI, before #209; AGX Orin,
NVMe) four Replaces over two live runs held it 1.2 to 1.9 s: 1.57 s for a Replace and 1.18 s for its
put back; on the second run, after the put-back fix (section 8), 1.9 s and 1.45 s. A small account's
Replace held the lock 46 ms and 15 ms. The live harness's
Replace of 20,000 facts and 5,000 relations, with another tab pinging throughout: the longest ping
waited 2.3 s before the savepoint change and 0.6 s after. The hold grows with the rows written; it
has not been measured at several sizes to confirm the shape.

### After the commit

The copy is promoted; the fact and entity caches are invalidated for every user (as a delete of all
of it does) and the embedding backfill asked for; the WebUI worker withdraws the USER MEMORY block
from the user's open and stored conversations synchronously, before the reply, as Delete All does
(nothing is marked removed, so item lines already sent stay: for a file of the same store they are
the same memories under new ids); note glosses are rebuilt; the slot is released; then the report and
`memory_graph_changed` are pushed.

**Put back is a Replace like any other.** The first design had put back write no new copy and leave the old
one in place. It shipped as an ordinary Replace that saves a copy of what it replaces: a put back is
undone the same way, and the copy protocol has one path.

## 8. Put back restores as stored

A put back reads the daemon's own copy, so it applies none of the rules meant for a file:

| Rule of a file import | Put back |
|---|---|
| Repeats within the file (facts, history, summaries, contacts) | Off: every row goes in. |
| History twins and the (fold, keeper) key | Off. |
| One-at-a-time relations | Off: both open values go back. |
| Unused-entity removal | Off: entities nothing names go back. The nightly sweep then removes any first seen more than 7 days ago that no row names, since the Replace removed the consolidation records, merge proposals and alias audit rows that may have named them. |
| Alias flattening and the link's refusals | Off: links written as stored (`memory_db_internal_alias_link_as_stored_locked`): an alias of an alias stays one, an entity with aliases can be one, and the user's own entity merged into another name keeps its flag and link. A cycle is the one link left out. |
| `alias_of` ignored on the user's own entity | Off. |
| An entity's `last_seen` raised to its `first_seen` | Off: the store does hold entities seen again in an older conversation. |
| Entity types outside the five extraction makes, read as `thing` | Off: the stored type. |
| Text bounds | Off. |
| Expired facts skipped | Off: restored as they were, hidden while expiry is on, until the store's prune. |
| Summaries past retention (`too_old`) | Off: the copy holds none past it when written; one that passed it since goes back and the nightly prune takes it. |
| The 200,000-row cap | Off: the copy is bounded by its 32 MiB. |
| The 100 flagged-row limit on the switch | Off. |
| Photos by name from the store being replaced | Off: a put back's photos come only from its copy (its `photo` member), given back when the image is still there (30e5a130). |
| **Stays:** an entity's canonical name, a preference's category, one self per user, the open-relation unique index | The store can't hold two; the copy has none twice. |
| **Stays, the one exception:** forget records made after the Replace | A fact forgotten since stays forgotten, with the relations it stated and the history under it, unless `forgotten=1`. |

**How it was found.** The first live run on the developer's store put back a copy and came up 29
entities and 2 relations short of what the Replace had removed: entities nothing named, an exact
repeat of a relation, and a second open value of a one-at-a-time relation. The put back had read the
daemon's own copy through the rules for a file. The tests had neither shape: their seed was written
through the store's own writers and made only named entities and distinct rows. The store was
restored from a database backup taken before the run, the put back was changed to restore as stored
(da3df524), and `test_put_back_restores_every_row_as_stored` now seeds each awkward shape by direct
SQL and compares the store row for row, and by row count of all six tables, through replace, put
back, put back. The re-run on the same account brought back every entity and relation, including
entities whose last-seen time is earlier than their first-seen time.

The downloaded copy, imported as a file (add, or Replace from that file), follows the import's rules
and is not exact. Only "Put it back" is.

## 9. What a Replace does not bring back

| Not brought back | Why it is acceptable, or what would fix it |
|---|---|
| Where each row was learned (provenance) | Conversation ids are local. Restored rows are unsourced, so forgetting a conversation won't remove them, and `dawn-admin memory summarize-missing` would summarise conversations again. Accepted; re-linking provenance was ruled out. |
| Consolidation batches (the Learned tab empties, batch undo goes) | Bound to conversations and pruned after 30 days anyway; the saved copy is the undo of the Replace itself. The confirm says so. |
| Alias audit history, merge proposals, citation audit | Local records. An imported alias gets a new audit row (reason "import"), so it can still be split; proposals are re-derived. |
| Embeddings | Derived. The backfill rebuilds them; search matches words only for some minutes. The confirm says so. |
| Access counts, last-cited times | Derived usage statistics; they rebuild with use. |
| Note glosses | Rebuilt from the notes after the commit. |
| From a file: entities nothing names, rows repeating another of the file, second open values of a one-at-a-time relation | The import's rules for a file; the preview says how many. Put back keeps them all. |
| Summaries past retention that the store still held | In neither the file nor the copy; the nightly prune would remove them; a preview doesn't count them as removed. |
| From a file: expired facts the store still held | An export leaves them out; the copy keeps them and a put back restores them. |
| Photos of entities whose name isn't in the file | A put back gives them back; their images keep permanent retention meanwhile. |
| A history row under a note gloss | Left out of the export with its gloss; neither path brings it back. |
| With the switch off for a Replace: texts past the import's bounds | The switch is on by default for Replace, and always for a put back. |

## 10. Testing

**Unit suites** (Unity, `:memory:` databases, made-up data):

| Suite | Cases | What it pins |
|---|---|---|
| `tests/test_memory_import.c` | 34 | The pipeline over version 1 JSON, DAWN text and pasted lists: idempotency, kept-current facts and preferences, forget records before and after `exported_at`, the forgotten switch, filter tagging, expiry under both settings, long facts and bounds, row caps, the round trip through the real export builder, files made before whole texts, the v119 hash repair, Forget Everything with alias records. |
| `tests/test_memory_db_insert.c` | 21 | Each insert helper writes every column it is given; the public create beside it writes what it did before; insert-if-missing reports a conflict and changes nothing; the alias core inside a caller's transaction writes the same rows as the public link and rolls back with the caller. |
| `tests/test_memory_import_v2.c` | 47 | Version 2 kind by kind: idempotency per kind, each conflict rule, history with and without its keeper, a value changed and changed back, aliases (new only, flattened, refused, unlinkable), the user's own entity in each store state with the switch off and on, the closed-relation count rule with fewer, equal and more copies, forgotten and unused rows, the cross-user id case, more than 500 rows of every kind, stops among the facts and among the relations, preview equal to commit throughout. |
| `tests/test_memory_export_v2.c` | 9 | The round trip through an empty user compared by content for all six lists; the same file into its own store adds nothing and the next export is the same bytes; the column classification; numbers under a decimal-comma locale; expired history; a seeded self entity. |
| `tests/test_memory_replace.c` | 47 | Replace, put back, put back; every failure (a refused row, a refused commit, a lost transaction, a stop, a copy that can't be written or is too large) leaving the store and the old copy byte-identical; a write during a Replace never lost; the snapshot read inside the hold; recovery in each state of the decision table, for two users; the waiting copy settled first; put back restoring every row as stored; the sweeps keeping to their own files. |

The shared seed store and the row-for-row comparison are in `tests/memory_export_fixture.c`. The
round trip seeds history of depth 2, a `merged_from`, a fact past 511 bytes (and a 3,000-byte one),
an alias of the self, a contact on an alias, closed duplicate relations, a literal object, an
expiring fact, a decayed confidence stored as a double product, a contact of a non-standard type and
a summary past retention.

**Fail first.** Each behaviour was broken in the source and its test seen failing before it was
accepted. The import, export and replace suites run clean under ASan and UBSan (that run confirmed a
use-after-free in row storage past 256 rows fixed, in #187); the pinned clang-tidy is clean on the
changed sources; the changed sources build with GCC 12 at release settings.

**Live harness** (`tests/live/`, an isolated daemon on fake providers and an empty database):
`test_memory_import.py` (size and empty refusals, a preview that writes nothing, commit then nothing
new, busy while a large import runs), `test_memory_export.py` (version 2 with counts matching the
database, headers, 401 / 403 / 400, nothing left in the directory, a 20,000-fact file arriving whole
after the unlink, 409 during an import, audit rows, the retired WebSocket request) and
`test_memory_replace.py` (the routes, 401 / 403 / 404, another tab's pings timed during a Replace of
20,000 facts, the export refused meanwhile, put back row for row, a copy left waiting found).

**Checked on the developer's store, by counts only** (no memory text read): previews of fresh JSON
and text exports reported every row known and nothing added, invalid, detached, failed or read as
outside text, with the switch on and off; after Forget Everything, an import of each version 1
export wrote every row back (#187); Replace with the store's own export, download of the copy, put
back and a final export previewing as nothing new, on a small account and on the full store, with
two entity photos carried, the audit rows present, no copy mark left behind, and the copies 0600 in a
0700 directory.

**Not verified:**

- A real power cut. The recovery table is tested by leaving files and marks in each state, not by
  cutting power between fsync and rename.
- Storage other than the Orin's NVMe (SD cards, network filesystems), where fsync and rename
  ordering may behave differently.
- The dialog at phone width and with a screen reader; a put back started from the dialog's first
  view after a page reload; the export control in more than one browser.
- A file near the 200,000-row cap through a Replace.

## 11. Open items and known limits

- **Embeddings after a Replace.** Every restored row is embedded again by the backfill; search is
  keyword-only until it finishes. Designed, not built: inside the same transaction, keep the
  embedding of each row whose text is unchanged (a fact's embedding is computed from its text alone,
  a summary's from its text, an entity's from its name), taken from current facts only, and only when
  the user's stored embeddings are marked as the current model's (`users.embeddings_model_id`).
  Estimated to add 0.3–0.5 s to the hold (not measured).
- **The hold's growth.** It grows with the store; a file near the 200,000-row cap would hold the lock
  far past the 5 s budget. The chunked design in section 7 is the fallback when the logged warning
  starts to fire.
- **Entity deletes still scan two tables.** With the subject key indexed (section 7), an entity's
  delete still scans `memory_entity_aliases` and `memory_entity_merge_proposals`, whose indexes lead
  with `user_id`: about 0.25 s of a Replace when another user has 400 rows in each.
- **A fact forgotten after a Replace stays in the copy** until the copy is replaced, removed or swept
  (7 days). A put back skips it, but the downloaded copy still holds its text.
- **A contact's label is not part of its identity.** The same value on one entity under two labels
  is restored once.
- **Two open values of a one-at-a-time relation** come back as one from a file (both listed); only a
  put back keeps both.
- **Entity canonical names are recomputed** from names on import. If the store's canonicalisation
  changes, a file's entities may match differently than they did when it was written.
- **Imported contact values are not format-checked** the way the WebUI's add is, by decision: a
  well-formed attacker address passes any format check, the preview lists every new contact and a
  send shows the address, a malformed value is refused at use, and the check would reject numbers
  the assistant saved as spoken when a user imports their own backup untrusted.
- **A `merged_from` link** whose other fact falls after the point where an import stopped is not
  made by a later import of the same file.
- **A relation date before 1970 is stored as no date** (every relation writer keeps only dates
  `> 0`); upstream of import, which matches the store (§12).
- **The export route answers any method but POST** as an export for the logged-in user.
- **A copy that can't be put in place, repeatedly**: if the rename keeps failing after a restart,
  every Replace is refused until the cause is removed.

## 12. Lessons

- **A test seed made through the code's own writers can't hold shapes only history makes.** The
  put-back defect (section 8) passed the whole Replace suite because no seed held an entity nothing
  named, an exact repeat, or two open values of a one-at-a-time relation; a live run on a real store
  found it. The fix to the tests was to seed those shapes by direct SQL and compare row for row.
- **Measure the hold, then look for a per-row cost inside it.** The first design estimated 3 to 6 s;
  the benchmark measured about 1.9–2.0 s, and half of that was a savepoint that protected nothing inside the
  caller's transaction.
- **A trust gate in the client is no gate.** The dialog hid the switch past 100 flagged rows while the
  daemon still honoured it (section 3).
- **Measure a simulated gain before keeping it.** The efficiency review rebuilt the Replace
  transaction's SQL shape in a scratch database (same SQLite, same table and index layout) and
  reproduced the hold. It predicted two one-line savings: skipping the per-fact savepoint inside a
  caller's transaction (about 0.9 s), and `ORDER BY id` on the keyword-index delete's select (up to
  0.4 s, since FTS5 flushes when a rowid is lower than the one before). In the real benchmark the
  savepoint change took the hold from about 1.88 s to about 0.95 s; the ORDER BY changed nothing
  (1,879 ms either way: `EXPLAIN QUERY PLAN` showed the real database already used
  `idx_memory_facts_user`, which yields one user's rows in id order) and was reverted. The select in
  `delete_user_fact_fts_locked` has no ORDER BY.
- **A reproduction that bypasses the store's writers can point at a bug that cannot occur.** A
  reviewer reproduced "a relation dated before 1970 loses its dates on import" by inserting negative
  epochs with direct SQL; the version 2 parser keeps `valid_from` / `valid_to` only when `> 0`. No
  writer stores a negative: `memory_db_relation_create_ex` binds the dates only when `> 0`, the
  import's insert helper binds them through `bind_positive_or_null`, and `memory_db_relation_close`
  refuses `valid_to <= 0`. So no backup can carry one, and the parser's clamp matches the store;
  changing only the parser would have had the import decide "closed" while the helper stored an
  open row. The real defect is upstream and separate: a date before 1970 is stored as no date (§11).
- **Compare whole stores, not rules.** The changed-back history row (section 5) was found by the
  round-trip test, which compares whole exports, after every per-rule test had passed.
