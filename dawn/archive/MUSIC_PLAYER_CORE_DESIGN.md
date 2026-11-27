# Shared Music Player Core

**Status**: SHIPPED. Built in six steps across PRs #67, #82, #86, #87, #90 and #91, 2026-10-19 to
2026-10-30 (last merge `a4bf9edf`). Later work on the same core: #138 (play a whole album in track
order, 2026-11-20), #146 (queues in their own database file, 2026-11-23), #147 (repeats in the
queue, filters on play and enqueue, 2026-11-24). Archived design record, as built.
**Last updated**: 2026-11-27.
**Related**: [MUSIC_STREAMING_DESIGN](MUSIC_STREAMING_DESIGN.md) (the WebUI/satellite music
transport this core feeds), [MUSIC_SEARCH_REDESIGN](MUSIC_SEARCH_REDESIGN.md),
[PLEX_INTEGRATION_DESIGN](PLEX_INTEGRATION_DESIGN.md). Mechanics in DAWN's
[ARCHITECTURE.md](https://github.com/The-OASIS-Project/dawn/blob/main/ARCHITECTURE.md) and
[docs/arch/subsystems/audio.md](https://github.com/The-OASIS-Project/dawn/blob/main/docs/arch/subsystems/audio.md).

DAWN plays music in two places: streamed to a browser tab or a Tier-1 satellite (Opus over the
music socket), and on the daemon's own speaker. Before this work those were two unrelated players.
This document records how they became one player core with two outputs, and why it is shaped the
way it is.

---

## 1. The problem

The WebUI stream was the capable player: a shared, persisted per-user queue, shuffle and repeat,
prefetch of the next Plex track, live pause and seek with the decoder kept open, failure rules
that stop a queue of unplayable tracks from spinning, and an LLM tool whose replies waited for the
real outcome of an open. The local speaker had none of that:

- one thread per track, the device opened and drained per track (a gap between tracks);
- a fixed 100-entry playlist, not persisted, no shuffle or repeat;
- pause stopped the thread and resume reopened and seeked, so **a Plex track downloaded again**;
- auto-advance went through an upward call from the audio layer into the tool, with a trylock to
  avoid joining itself;
- its own failure count; a mid-track decode failure just stopped;
- queue actions refused ("available on the web interface") although the tool advertised them;
- the tool said "Now playing" before the open had happened.

The only shared piece was `music_open_track()` (the library path check and the Plex download).

Reading the WebUI player showed that about 70% of it was not WebUI logic at all: the open
tickets, the control lock, prefetch, the shuffle plan, the advance and failure table, flag-based
pause and seek, position tracking, the queue and its persistence, and the tool body. What really
belonged to each output was small:

- **WebUI:** mono-to-stereo expansion, resampling to 48 kHz, Opus, the write ring, closed-loop
  pacing, quality reconfiguration, JSON events, telling sibling tabs.
- **Speaker:** device open, rate/channel conversion, volume, a blocking write with underrun
  recovery, drain or drop.

So the design pulls the 70% into a Layer-2 core in `src/audio/` that both outputs drive, rather
than teaching the speaker each feature again. Being Layer 2, the core builds with the WebUI off,
which the speaker needs.

A second goal came from a bug in the WebUI player itself: **"previous" under shuffle ignored the
direction**. It drew a random track (and consumed the pick planned for "next"), and it set the
queue index while the stream thread still ran, so an auto-advance landing in between left the
index and the playing track disagreeing. The core adds a real play history.

Plex is not meant to be the last remote source, so remote handling keys on
`music_source_is_remote()` rather than on Plex by name.

---

## 2. Modules

| Module | Role |
|---|---|
| `music_nav.c/h` | Pure, no locks or threads: the play history and `music_nav_pick()`, the one rule for what plays next. The caller's lookup turns a path into a queue position, so it needs no queue type. |
| `music_queue.c/h`, `music_queue_apply.c`, `music_queue_db.c` | The queue type and its size constants, the per-user registry, every structural edit (one insert, one remove, one clear, one add), the attached player places, the change listener, persistence. |
| `music_player.c`, `music_player_track.c`, `music_player.h` | The player: its thread, control lock, open tickets, pause and seek, prefetch, the advance and failure rules, references and shutdown. |
| `music_open.c/h` | Opening a library track for every player: the path check, then a local open or a cancellable Plex download. |
| `music_speaker.c/h` | The local speaker: one player on its owner's queue, an output through the audio backend (ALSA or PulseAudio), volume and ducking. |
| `src/webui/webui_music.c` (Layer 4) | The WebUI output only: expansion, resampler, Opus, write ring, pacing, quality, JSON, and the session-to-player lookup. |
| `src/tools/music_player_tool.c` (Layer 3) | The music tool's one body over whichever player the caller has. |

The old speaker loop (`flac_playback.c`) and the tool's private playlist are gone.

---

## 3. The output abstraction

A player plays one user's queue to one output, given as `music_output_ops_t`:

| Function | When | What the WebUI does | What the speaker does |
|---|---|---|---|
| `track_begin(info, gapless, &read_frames)` | A track starts. May block. `FAILURE` means this output can't render it. | Rate check, resampler set-up, read size; a natural advance (`gapless`) keeps the pacing estimate | Rate check, converter rebuilt if the format changed, opens the device now (so a device that won't open fails the track and the player's rules skip or stop) |
| `write(pcm, frames)` | Every read, at the source rate. Paces the player. | Expand, resample, encode, queue, sleep on the pacer (a ~2 s lead) | Apply volume and ducking, convert, blocking write; reopens the device after a pause, a seek or a device switch |
| `halt(kind)` | The audio stops being written: `PAUSE`, `FLUSH` (seek, skip, stop) or `IDLE` (nothing left) | Resets the pacing estimate | Pause and idle drain (~85 ms), flush drops; then closes the device |
| `notify(event)` | State changed, position (about once a second), or an error | JSON frames to the tab | Logs errors; the listener hears outcomes in the tool's reply |

Every function runs on the player's thread with no player lock held, except `notify`, which a
control request may also call while holding the control lock, so it must be thread-safe and must
never take the control lock. None runs after `music_player_shutdown()` returns, so the output can
be freed then.

`write` paces the player. That is what lets the same thread loop serve a paced network stream and
a blocking device write, and why a speaker whose device won't open still sleeps for the frames'
playing time: the queue mustn't race through in silence.

The `gapless` flag carries the invariant from the WebUI's transport: on a natural advance the
listener still holds the ended track's last ~2 s, so the state change is tagged to apply after
that buffered audio plays out, and the pacing lead is kept. User skips are not tagged and flush.

---

## 4. The queue

### Ownership

- A signed-in user has **one shared, persisted queue**. Every player of that user (each WebUI tab,
  a Tier-1 satellite signed in as them, the speaker when they own it) plays the same tracks.
- Anyone else (an unauthenticated connection) gets a private queue, freed with its player.
- Shuffle and repeat are properties of the queue, not of a player.
- **Each player keeps its own place in it.** Two tabs can play different tracks of the same queue.

### Places follow edits

A player's place is a `music_queue_pos_t` attached to the queue and guarded by the queue's
`queue_mutex`, the same lock as the tracks. Every structural edit moves every attached place:

- an insert moves places at or after the insert point down one (an append moves nothing);
- a remove moves places after it up one; a place on the removed track stays, now on the track that
  took its place;
- a replace or clear puts every place at the top.

Before this, an insert at the top by one tab never moved a sibling (its next replayed its own
track), and a remove adjusted siblings only after the lock was released, through a walk over every
connection, from an index that could be stale. The first design had the remove walk take each
player's `state_mutex` in turn under `queue_mutex`; keeping places in the queue under `queue_mutex`
alone was simpler, needed no player type in the queue module, and closed the window for inserts as
well as removes.

### A track the queue lost

A player keeps the track it picked even when another player edits the queue around it:

- **Another player replaced the queue:** the player plays on and reports its own track. If the new
  queue holds that track, the player adopts its place there; otherwise it is off the queue
  (`queue_index: -1` with `track` set) and next starts from the new queue's top.
- **Another player removed the playing track** (or a full-queue insert dropped it): it keeps
  playing. Next plays the track that took its place, previous the one before it. `music_nav_pick`
  takes this as a `lost` flag.

The client contract follows: a tab decides "track changed" by the track's path, not by the index,
since the index can change to -1 while the same track plays on.

### Edits and limits

- One insert (`music_queue_insert`), one remove, one clear and one add (append or replace) replace
  the insert loop that had been copied into seven places in the WebUI handlers and tool.
- A queue holds `MUSIC_QUEUE_MAX` (250) tracks. A full queue drops its last track to make room for
  an insert above the end, and refuses an append.
- The queue keeps repeats: a track can be queued more than once (#147). Earlier, the tool's add
  skipped tracks already queued while the WebUI's did not; one rule now holds for both.
- `music_queue_find(path, hint)` is the one nearest-copy search: with repeats allowed, a path
  resolves to the copy nearest the position it was recorded at.
- Library lookups happen before `queue_mutex`; persistence writes under it.

### Telling other players

A change made by one player reaches the others through one registered listener
(`music_queue_set_listener` / `music_queue_announce`), called with no queue lock held and told
which player made the change (its own listener already knows). The WebUI's listener sends the new
state to the tabs playing that queue. Players are never walked to deliver it. Every edit also bumps
the queue's `generation` (the `queue_rev` clients see); a replace or clear also bumps
`replace_epoch` (which clears play histories, below).

### Persistence

Queues and their shuffle/repeat state are saved in `{data_dir}/music_queue.db`, on their own
connection (#146). They were first kept in `music.db`, the file the library scan and Plex sync
write in long transactions; a queue save runs under the queue lock, so it could wait up to the
5 s busy timeout behind a scan and stall music controls, the speaker's next track and direct voice
commands. The new file is filled once from `music.db` on first open (`PRAGMA user_version` marks
it done, so a queue cleared later isn't brought back). Deleting a user deletes their saved queue.

---

## 5. Play history

Each player has a back/forward list of what actually played, like a browser's:

- **Up to 50 entries** (`MUSIC_HISTORY_MAX`), in memory only. Closing a tab or restarting DAWN
  starts it empty.
- **Paths, not indices.** Queue positions move as tracks are added and removed (and other tabs
  edit the queue), so stored indices go stale. Each entry is a copied path with a hint (its
  position when recorded) and resolves lazily to the copy nearest the hint. An entry no longer
  queued is skipped and dropped.
- **Recording:** an entry is pushed when a track starts that isn't a step through the history;
  forward entries are cut first.
- **The shuffle plan is the first forward entry.** Planning a random next (for the prefetch) writes
  it as the history's next entry; next, auto-advance and the prefetcher all read it from there.
  The separate planned-pick fields were deleted, leaving one source of truth, so the track
  prefetched is the track that plays.
- **Failures:** an auto-advance pick that won't open, or opens and produces no audio, is dropped
  from the history (previous mustn't go back to it). A track the user picked stays: playback
  stops on it, and previous goes to the one before.
- **Clearing:** when any player replaces or clears the queue. Each history remembers the queue's
  `replace_epoch` it belongs to and clears itself lazily on the next pick when that differs. Kept
  across shuffle toggles.

What "previous" does:

| Mode | Next | Previous |
|---|---|---|
| Shuffle | Walk forward through the history; past its end, a new random pick (never the current track; a one-track queue follows the in-order rule) | Walk back through the history. With nothing earlier it says so ("Nothing earlier to go back to"; the WebUI shows an info toast, `NOTHING_EARLIER`) and playback carries on: no random pick, no wrap |
| In order | The next queue entry; wraps only under repeat-all | The previous queue entry; wraps only under repeat-all |

In order, the history is recorded but unused: the arrows follow the queue panel, which is what the
user sees.

**Step order.** `music_player_step` asks dry whether a move happens, stops and joins the thread
only if it does, and only then commits the pick. Picking before the stop (as the old code did) let
an auto-advance change the place in between, which would corrupt the history. Nothing is lost by
the order: the stop happened anyway, and a finished prefetch survives the join. The browser no
longer flushes its buffer early for previous, since the server may now decline it.

---

## 6. What plays next: one decision table

The rules had been split across four or five functions. They now live in one pure function,
`music_nav_pick(history, queue, request)`, called with the caller's queue lock held. The request's
reason is one of:

- **USER**: next or previous was asked for (optionally dry: only "would a move happen?");
- **AUTO**: the track ended or wouldn't play;
- **PLAN**: what the next automatic advance will play, for the prefetch.

**AUTO**, checked in this order:

| Condition | Result |
|---|---|
| Queue empty | Stop: end of queue |
| The track failed and repeat-one is on | Stop at once (replaying it would fail the same way) |
| As many tracks in a row failed as the queue holds | Stop: "None of the queued tracks would play" |
| `MUSIC_NAV_MAX_FAILED` (5) in a row failed | Stop: "Stopped: several tracks in a row wouldn't play" |
| Repeat-one | Replay the same track |
| Shuffle after a failure | Step to the next entry **in order**: random picks can repeat, so a few playable tracks could go untried before the cap |
| Shuffle | History forward, else a new random pick (a one-track queue replays its track) |
| In order, past the end | Wrap under repeat-all, else stop: end of queue |
| In order | The next entry |

**USER** ignores repeat-one (next moves on) and follows the table in §5. **PLAN** plans nothing
under repeat-one (the current track replays) or for a one-track shuffle; otherwise it gives the
history's next entry or plans a new random one as that entry, or the next/wrapped entry in order.

"Failed" means the track produced no audio: it wouldn't open, errored before any audio, or hit EOF
at once (a truncated file). Counting EOF-at-once is what stops a repeat-all queue of empty files
from spinning. A track that fails **mid-track** reports "Couldn't play the rest of this track" and
the queue advances; it doesn't count toward the caps, since it played. One error notice goes out
per run of failures, not one per skipped track.

---

## 7. Opening and prefetching tracks

- **One way in.** Every track a player plays is opened by `music_open_track()`: the path check
  (a local path must resolve inside `[paths] music_dir`; a `plex:` path must be a well-formed part
  key), then either a local open or a Plex download to a temp file, unlinked once open. The
  download is cancellable through the player's stop flag, so a stop's join waits about a second
  at most.
- **Opens run on the player's thread** (or its prefetch helper), never under the control lock.
  A control request records a **pending open** with a new ticket and starts the thread; the
  thread opens it and publishes the outcome on the ticket. A request never blocks on the open.
- **Tickets.** `music_player_await(ticket, timeout)` returns the outcome: `PLAYING`, `FAILED`,
  `UNREACHABLE`, `CANCELLED` (a stop or newer request replaced it), `PENDING` (still opening when
  the wait ended), `PREEMPTED` (another control request wants the lock) or `CLOSED` (the player
  shut down). This is what makes tool replies truthful (§10).
- **Prefetch.** After a track starts, the player plans the next one (`music_nav_pick` with PLAN)
  and, if it is from a remote source, starts one helper thread to download it. When that track
  comes up it opens at once from the prefetch; any other prefetch is dropped. A planned track
  that changes (a queue edit, a shuffle toggle) drops the old prefetch. Prefetch errors are never
  reported: the real open reports them. When its track comes up the player waits for the helper to
  finish instead of cancelling it; after a stop, and whenever the thread exits, the helper is
  cancelled and joined, so the stop stays short.
- **Loading state.** A remote track that isn't prefetched shows `loading` while it downloads.

On the speaker, prefetch is new, and so is keeping the decoder across a pause: a paused Plex track
no longer downloads again on resume.

---

## 8. Pause, seek and the thread

- **One thread per playing player**, started on the first request and exiting on a stop, plus at
  most one prefetch helper. For the speaker that is one thread per playing period instead of one
  per track, with no trylock auto-advance and no upward call from the audio layer.
- **Pause** is a flag. The thread stops writing and halts the output with `PAUSE`; the decoder
  stays open and in place. Pause and resume take only `state_mutex`, never the control lock or
  the queue lock, so a phone call's pause never waits behind a Plex open or a queue save.
- **Seek** is queued and applied by the thread between reads (paused too), followed by
  `halt(FLUSH)`: it never stops the thread or a prefetch. A track still opening has nothing to seek
  in, and the seek is refused.
- **Stop** unloads the track, leaving the player stopped at position 0 with the queue and its place
  untouched. User controls that change the track (play, next, previous, removing the current
  track) stop and restart the thread; on the speaker that reopens the device, which is a
  user-initiated cut anyway. Natural advances are gapless on both outputs.
- A thread run always ends with `halt(FLUSH)`, and any request still waiting resolves as
  cancelled, so a waiting tool never hangs.

---

## 9. Failure rules

| Case | What happens |
|---|---|
| A track the **user picked** won't open | Playback stops on it with "Couldn't play this track"; not skipped. Previous goes to the one before. |
| Its server is unreachable | Stops with "The Plex server isn't reachable" (`PLEX_UNREACHABLE` to the WebUI) |
| An **auto-advance** pick won't open | Skipped, counted toward the caps in §6 |
| An auto-advance pick's server is unreachable and **no queued track is from another source** | Stops with one message, rather than waiting out the same connect timeout on every track |
| ...and the queue has tracks from another source | Skipped like any failure |
| A track fails mid-track | Notice, then the queue advances |
| The output refuses a track (format, or the speaker's device won't open) | Treated as a track that won't open |
| The speaker's device fails a write | Closed, reopened on the next write; the failed frames take their playing time; logs throttled to one per 5 s |

The unreachable stop originally read "the queue is all remote"; it became "no queued track from
another source", which is what actually predicts that every remaining open would hang on the same
server once there is more than one remote source.

---

## 10. One tool body over whichever player the caller has

`src/tools/music_player_tool.c` is the music tool's playback actions (play, enqueue, select N,
next, previous, pause, resume, stop, remove, clear, shuffle, repeat) written once against
`music_player_t`. It moved down from the WebUI's tool file, with WebUI state frames replaced by the
player's `notify` and the queue listener. `search` and `library` need no player and stay in
`music_tool.c`, which also does the routing.

**Routing**, for every action that needs a player:

1. A session with a player of its own uses it: a WebUI tab, or a Tier-1 satellite with a music
   socket (`music_player_for_session()`, weak `NULL` without the WebUI).
2. Otherwise the local speaker, **for its owner only**, and only from the local mic, a messaging
   channel or no session (the scheduler, a briefing, MQTT) (`music_tool_speaker_allowed()`).
3. Anything else, including another user, a closed tab, a satellite without a music socket (Tier-2,
   or a Tier-1 built without Opus) and a background job, gets "Music can't play from here; nothing
   changed". With no speaker at all (no backend, no device, server mode): "There's no speaker to
   play music on".

The volume tool falls back the same way.

This also closed a problem found while designing it: a messaging turn, a background job or a turn
whose tab had closed used to fall back to the house speaker, playing music at home for someone who
wasn't there.

**Truthful replies.** A play-type action starts the track, sends the state event at once (so the
listener shows "playing", or "loading" for a remote track), then waits on the ticket and words the
reply from the real outcome: "X is playing", "X couldn't be played", "X can't play: the Plex
server isn't reachable", "X is still loading and starts when it's ready". A call for the model
waits up to 15 s; a direct voice command waits 250 ms, since it runs on the voice loop. A reply for
the model carries a compact state footer (`[queue: ... | now ... | shuffle | repeat]`) so the model
can correct itself; spoken direct replies don't.

**Who waits for whom.** The tool takes the player's control lock. A model call waits its turn. A
caller that mustn't wait (the WebSocket thread for actions that stop or replace playback, a direct
voice command, a speaker rebind or shutdown) **preempts**: it signals first, and a model call
waiting in `await` for a slow Plex open returns `PREEMPTED` ("was still loading when another music
request came in, which may change it") and releases the lock. The voice loop never stalls behind a
download.

**Lifetime.** Players are reference-counted. The WebUI's lookup proves the connection is still
registered, takes the connection's teardown lock, then takes a reference on its player, so a tab
closing mid-call can't free the player under the tool. Teardown calls `music_player_shutdown()`
(control requests refuse from then on, a waiting request returns `CLOSED`, no output function runs
again), drops its reference, then frees the output; the last release frees the player. A tool call
racing a tab close gets "That player has closed; nothing changed". This closed a known
use-after-free window where the tool read a tab's music state just before the tab was freed.

**Albums and filters** (later work on the same body). `play`/`enqueue` with `album:` play a whole
album in disc, track and path order; an ambiguous name lists up to 10 albums with ids for the
model to pick from, and changes nothing (#138). `play`/`enqueue` with a query build it through the
same filter builder `search` uses, so `artist`, `album`, `title`, `genre` and years are honoured; a
miss inside the filters adds nothing and says what was searched (#147).

---

## 11. The speaker

- **One player, on its owner's queue.** The owner is the local device's user (whoever the local mic is
  assigned to, else `[memory] default_voice_user_id`, else user 1). The speaker plays that user's
  shared, persisted queue: a queue built in the WebUI appears on the speaker, and the owner's tabs
  show and edit what the speaker plays.
- **Owner changes** take effect on the next music request: the old owner's music stops and a
  player on the new owner's queue takes its place.
- **Who may use it** is the routing rule in §10: the owner, from the local mic, a messaging channel
  or no session. **Pausing isn't gated**: a phone call pauses it, and so does a cancel phrase on the
  local mic when no reply is being spoken. The pause takes only `state_mutex`, tries the speaker's
  own lock for up to 250 ms, and waits briefly for the device to close so the phone path finds it
  free.
- **The device** is opened at the configured rate (only the converter changes per track) when a
  track starts, kept open across a natural advance, and closed on every halt: pause and the end
  drain (~85 ms), seek and stop drop. A playback-device switch moves playing music to the new
  device at the next write.
- **Volume** (0 to 2, above 1 amplifies) and **ducking** (30% of the set volume while someone
  speaks) are applied to the samples as they are written. The old ducking changed the stored
  volume, and music stopping while ducked left it low (the next duck compounded it); applying it
  at write time never touches the set volume.
- `music_speaker_is_playing()` (the device is open, lock-free) is what the voice loop reads for
  ducking and for the spoken cancel.

---

## 12. Locking, in one paragraph

Per player, the **control lock is outermost**: one control request at a time, taken before the
WebUI's connection registry (a broadcast), the queue's `queue_mutex`, then the player's
`state_mutex`; the player's thread and prefetch helper never take it, and output functions run with
no player lock held (except `notify`, §3). Places and tracks share `queue_mutex`; persistence writes under it, library
lookups happen before it. The speaker's own lock is taken before a player's control lock (an owner
change shuts the old player down holding it). The full ordering, including the WebUI teardown lock
and the preempt rules, is in
[ARCHITECTURE.md § Mutex Lock Ordering Hierarchy](https://github.com/The-OASIS-Project/dawn/blob/main/ARCHITECTURE.md#mutex-lock-ordering-hierarchy).

---

## 13. Decisions

1. **Speaker queue: the owner's shared queue.** First decided the other way: a private,
   unpersisted speaker queue, on the grounds that a browser "play" replacing the owner's queue
   would also replace what the speaker plays. **Reversed** when the speaker moved onto the core:
   the shared queue is the point (build it in the WebUI, play it at home), the "replace from
   another surface" effect is exactly how two tabs already behave, and a separate list per tab or
   speaker can be added later as named lists. Routing became owner-only at the same time, and the
   speaker rebinds when the owner changes.
2. **History in order is unused**: the arrows follow the queue panel.
3. **Previous under shuffle with nothing earlier** says so and leaves playback alone; no random
   pick, no wrap.
4. **History: 50 entries**, cleared when any player replaces or clears the queue, kept across
   shuffle toggles.
5. **Speaker pause drains (~85 ms) and closes the device**; resume reopens it. The decoder stays
   loaded, so resume is instant and nothing downloads again.

Rejected along the way: a remove walk over every player's `state_mutex` (places live in the queue
instead); a queue-changed event fanned out by walking players (one queue listener instead); keeping
the Plex-only checks (generalized to "remote source").

---

## 14. Delivery

| PR | Merged | What it did |
|---|---|---|
| #67 | 2026-10-19 | Play history on the WebUI player (`music_nav.c`); the shuffle plan as the history's next entry; pick after the stop; a tab plays on its own track when another replaces the queue |
| #82 | 2026-10-24 | The queue moves from the WebUI to `src/audio` (registry, one insert, one add, persistence); `WEBUI_MUSIC_*` sizes become `MUSIC_*` |
| #86 | 2026-10-28 | Dead code out; `music_nav_pick()` as the one decision table; `music_source_is_remote()` |
| #87 | 2026-10-28 | Player places attached to the queue, following every insert and remove under `queue_mutex` |
| #90 | 2026-10-29 | The output functions; the player state split from the WebUI session; the core moved to `src/audio`; player tests over a fake output |
| #91 | 2026-10-30 | Reference-counted players and shutdown; the one tool body; the speaker on the core with its owner's queue; `flac_playback.c` removed |
| #138 | 2026-11-20 | Play a whole album in track order (album artist, track and disc tags) |
| #146 | 2026-11-23 | Queues in their own `music_queue.db` |
| #147 | 2026-11-24 | Repeats in the queue; play and enqueue honour filters; one disc of a multi-disc set |

Each step shipped on its own with no visible change until #91, which changed the speaker (an
upgrade note covers it: the speaker plays the local device owner's queue, and other users' music
and volume requests on it are refused).

---

## 15. Differences from the original plan

- **Module names and API.** The planned `music_local.c` is `music_speaker.c`. `play_index` became
  `music_player_play(path, hint)` (looked up by path near the hint after the stop, so another
  tab's edit during the stop can't pick the wrong track). `unref`/`detach`/`MUSIC_PLAYER_GONE`
  became `music_player_release()` and `music_player_shutdown()`, with `control_lock` refusing and
  `await` returning `CLOSED` on a closed player. `music_player_is_active()` for ducking became
  `music_speaker_is_playing()` (the device is open).
- **Place tracking.** Planned as a list of attached players whose `state_mutex` a remove would
  take one at a time; built as places in the queue under `queue_mutex` alone, which also covers
  inserts and needs no player type in the queue module.
- **Telling sibling tabs.** Planned as a `MUSIC_EVENT_QUEUE_CHANGED` player event; built as a
  queue listener (`music_queue_set_listener`/`_announce`).
- **Search and library** were to move into the shared tool body; they stayed in `music_tool.c`,
  which handles them without a player and routes the rest.
- **Speaker device open.** Planned lazily on the first write; built at `track_begin`, so a device
  that won't open fails the track and the normal skip/stop rules apply (and on the first write
  after a pause, seek or device switch).
- **Speaker queue.** Planned private and unpersisted; built on the owner's shared queue (§13).
- **`flac_playback.c`** was to keep the volume globals as a thin wrapper; it was removed entirely,
  the volume moving to `music_speaker.h`, and ducking became a gain at write time.
- **Unreachable stop.** Planned as "the queue is all remote"; built as "no queued track from
  another source".
- **Queue storage.** Planned with no change to `music.db`; queues later moved to their own file
  (#146).
- **Repeats.** The queue's add first skipped tracks already queued; it now keeps repeats (#147).

---

## 16. Not built

- **Previous inside the held-advance window.** After a natural advance the listener still hears
  the old track's last ~2 s while the server has moved on, so "previous" pressed then goes back
  from the new track. Deferred.
- **Previous restarting the track** when pressed more than a few seconds in, as most players do.
  An idea, not built.
- **Named lists**: a list per tab or per speaker, beside the shared default queue.
- **Audio-level ownership of music start-up and shutdown.** Plex client set-up and clean-up, and
  the wait on every player's thread at shutdown, are still owned by the WebUI's music clean-up
  rather than the audio layer.
- **Music in `--server` mode.** The music library and decoders aren't started there, so neither
  the WebUI stream nor the queue store runs in that mode.
- **No unit harness for the tool body** (`music_player_tool.c`); the player, queue, history,
  speaker and routing rule each have one.
