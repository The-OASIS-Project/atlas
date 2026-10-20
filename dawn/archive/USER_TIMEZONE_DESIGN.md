# Each user's times in their own zone

**Status:** shipped October 2026 in DAWN PR #64 (foundation), PR #65 (the switch, plus the
scheduler work it surfaced) and PR #70 (the WebUI in the user's zone, and the scheduler's
remaining ring endings). This is the as-built record; the code is the source of truth:
`src/core/tz.c`, `src/core/user_tz.c`, `src/core/scheduler_recur.c`,
`src/auth/auth_db_migrations_v107.c`, `src/auth/auth_db_migrations_v108.c`,
`www/js/core/time.js`.

## 1. The problem

DAWN stores and sends **instants** (epoch seconds, ISO `Z`), and the WebUI and Aurora turn them
into clock times in the browser. Those were always right.

Where the **server** turned an instant into a clock time, or a clock time into an instant, it
used the daemon's process zone (`TZ`, from `[localization] timezone`). A user's own
`user_settings.timezone` reached one prompt line and nothing else. So a user in Los Angeles on a
New York server was told New York times by the time tool, the turn's time line, calendar answers
and reminders, and "remind me at 7 am" fired at 4 am Pacific.

Two data problems had to go first:
- **"Never chose" looked like "chose UTC":** the column defaulted to `'UTC'` and the client sent
  `'UTC'` when nothing was selected.
- **The zone list offered two names that aren't zones:** `America/Honolulu` and `Asia/Mumbai`.

## 2. Scope

**In:** every place the server parses or renders a clock time for a user, i.e. what Friday reads,
says, writes or schedules.

**Out:**
- **Logs and housekeeping** stay on the server's clock (greeting, backup hour, memory decay,
  metrics, scheduler log lines, dawn-admin listings).
- **Already zone-independent:** weather and stocks (their own zone), outgoing email `Date`
  headers (they carry an offset).
- **Household telemetry (`stat_tool.c`)** describes the house's day, so it stays on the house
  zone.
- **`time_query_parser`'s fuzzy windows** ("last week") stay as they are: a window of a day or
  more.

## 3. Design

### `tz.c`: clock times in a named zone (Layer 1)

Depends only on libical, which became a required dependency. No process `TZ` is touched.

- **`tz_lookup(name)`** returns a zone libical lists, UTC by any spelling, or a current name for
  an old one (`tzdata.zi`, so `Asia/Calcutta` is `Asia/Kolkata`); NULL for anything else. It never
  passes an unlisted name to libical, which would load a file and grow its zone array without
  bound. Zone names are copied once, on first use, because libical frees a builtin zone's
  location string on first load.
- **`tz_daemon_init(configured)`** resolves the daemon's zone once, after config and environment
  overrides (so `DAWN_LOCALIZATION_TIMEZONE` counts): the configured name, else `TZ` (a name, or a
  `:/path` matched by realpath or file content), else `/etc/localtime` (realpath, else content,
  with `/etc/timezone` only as a hint), else UTC. It may load any zone in the system's zoneinfo
  (`CET`, `EST5EDT`). It warns when it can't resolve a name (a POSIX `TZ` string) or when libc's
  offsets disagree with the zone found (a bind-mounted `/etc/localtime`).
- **`tz_wall` / `tz_from_wall`** convert between an instant and its local clock reading. One DST
  rule, RFC 5545 §3.3.5: a skipped time moves forward by the gap (02:30 on spring-forward day is
  03:30), a repeated time takes the earlier instant. `tz_mktime` applies the same rule and ignores
  `tm_isdst`.
- **`tz_local`** fills a full `struct tm`, `tm_gmtoff` and `tm_isdst` included (glibc's `%z`
  prints nothing when `tm_isdst` is -1); `tm_zone` is not set, so callers print the zone's name.
- **`tz_parse(text, zone, &t)`** replaced `iso8601_parse` at every call site. With an offset it is
  that instant (fractional seconds allowed, so Discord's timestamps parse); without one it is read
  in `zone`; `HH:MM` alone is the next time that clock time comes. Years are bounded to 1-9999.
- **The calendar converts through it** (`calendar_rrule.c`, `calendar_ical.c`), so expansion,
  cancelled dates and moved instances share the one rule.

### `user_tz(user_id)`: whose clock (Layer 2)

Returns the user's setting when it names a zone, else `tz_daemon()` (also for a guest). Never
NULL. Rules for callers:
- **Resolve once per entry point** (a turn, a tool call, a fired event, a WebUI request) and pass
  the zone down; never per row in a loop. The turn's zone rides on `composed_prompt_t.zone`.
- **Never call it holding the auth_db lock** (it reads `user_settings`), or another lock it could
  nest under: the session's device notices take their zone before `history_mutex`, the phone tool
  before its mutex.
- No cache: one prepared statement, a few microseconds.

### Display

The turn's time line names the zone and gives the ISO offset ("Saturday, 2026-10-17 16:13
America/New_York (ISO: ...-04:00)"); the time tool answers "The time is 04:17:15 PM
(America/New_York)". libical can't give the abbreviation in force, so names are used. The
prompt's separate "Timezone:" line is gone.  (That is the tool's answer to the model; in
`direct_only` mode it speaks a persona line without the zone.)

### Settings

- **v107** sets `'UTC'`/NULL to unset (`''`, "same as server"), corrects the two bad list names,
  and refetches calendars once (their expansion rule changed).
- The getter returns `''` when unset; a save refuses a name `tz_lookup` rejects and says why.
- Both zone dropdowns (My Settings, and the server's `[localization]`) list every zone the
  browser knows, sorted by current offset; My Settings starts with "Same as server (zone)".

## 4. What uses the user's zone

- **Clock and parsing:** the turn's time line, the date and time tools, every calendar and
  scheduler time argument; new and edited calendar events are written in the user's zone.
- **Calendar:** event output and repeat-instance keys, the day/week/month windows a message asks
  about and their all-day date bounds, "today" (midnight to midnight there, so a DST day is 23 or
  25 hours), the WebUI calendar pull, the calendar focus adapter.
- **Per-turn context:** retrieved item dates, memory summary dates, device-notice times.
- **Tool output:** email listing rows (formatted from each row's epoch; Gmail's header string is
  the fallback) and digest rows, Discord read transcripts, phone delete previews, the research
  report's date.
- **Memory extraction's anchor date** (the date "yesterday" is resolved against), from one
  builder, `memory_extraction_anchor_line()`. Benchmarks are unaffected: their user has no zone
  and they set no daemon zone, so it stays UTC.
- **The WebUI** (#70). It sends instants and used to format them in the browser's zone, so a
  user set to Los Angeles in a New York browser heard 7 AM and saw 10 AM.
  - **Delivery:** the authenticated `session` frame carries `timezone` (`tz_name(user_tz(user_id))`, the zone
    in force), and a My Settings save sends `timezone_changed` to the user's browser connections
    (it may repeat the current zone). Both are in `docs/WEBSOCKET_PROTOCOL.md`; Aurora reads the
    same two frames.
  - **`DawnTime`** (`www/js/core/time.js`) formats instants with that `timeZone` and does the
    day math: a "civil date" is a local `Date` at midnight whose fields are the zone's calendar
    date, so calendar arithmetic works on it unchanged, and only `startOf()` turns one back into
    an instant (the zone's first instant of that day, after a skipped midnight when there is
    one).
  - **Users:** the calendar (grid, window edges, buckets, detail), the scheduler panel, history
    groups and export file names, memory panels, chat export, the document library, the admin
    pages. The calendar, scheduler panel and history redraw on a zone change. Relation dates in
    the memory panel stay UTC on purpose (a bare date is stored as UTC midnight).
  - **Settings hints:** Localization says it is the server's default, My Settings that it is the
    user's own.

## 5. The scheduler

### Repeating events on the owner's clock

`sched_next_occurrence()` (`scheduler_recur.c`) computes a repeating event's next time in its
owner's zone, from the occurrence the row stood for rather than from now:
- **The occurrence** is `original_time` (HH:MM, derived from the parsed instant at create and
  update) on `fire_at`'s date; for a snoozed row whose occurrence would come after `fire_at`, the
  day before (compared as instants, so a snooze within the fall-back hour keeps its day).
- **The next** is the first matching day after it whose time is after now, stepping whole days on
  the clock. So an alarm dismissed after midnight doesn't skip a day, cancelling tomorrow's skips
  only that one, and one missed during downtime fires once.

**v108** moved each live repeating row's `original_time` from the daemon's clock to its owner's,
at the moment the row fires, so nothing fires at a new time. When the owner's clock puts it on
another day, a weekdays/weekends/custom rule becomes custom with its days rotated to match (also
for rows with no stored time). A row in `migration_marks` makes it run once; only an existing mark
counts as done, and any other SQL error fails the migration so it runs again.

### Every ring ends

Reviews of the switch found several ways a repeating event's series silently stopped, because a
ring never ended (and the next occurrence is scheduled when it ends):
- a reminder or timer auto-dismissed after its chime;
- a recurring task skipped as missed after downtime;
- an alarm dismissed at the snooze limit;
- an event of a user who doesn't own the local speaker (no sound thread was started);
- an earlier ring cut off by a newer one.

As built:
- **Every ring has a thread that ends it.** A timer or reminder ends with its chime, however it
  stopped. An alarm runs its full time-out even when its sound is cut, then times out.
- **Endings are conditional and bound to their firing:** `scheduler_db_end_ring(id, fired_at,
  status)` changes a row only while it is still ringing from that firing. A user's dismiss at the
  same moment can't double-schedule, and an old thread can't end the row's next ring.
- **The local speaker's sound has one owner**, a generation number a new audible ring takes
  (the previous thread stops when its generation moves on). Another user's event rings silently,
  outside it.
- **Dismiss and snooze write the row first, then stop the sound only if their event owns it**,
  so stopping your own ring doesn't silence another user's.
- **A firing that ended during its announcement never takes the speaker:** the row is checked
  before the claim and after it; an unreadable row rings rather than going silent.
- **With no id,** dismiss and snooze mean the caller's own ringing timer, alarm or reminder (a
  signed-in user), else the one the speaker is playing, else the last one fired.
- **Snooze** applies only to a ringing timer, alarm or reminder (a running task or briefing is
  `ringing` too), and only from `ringing`, so two at once count once; the scheduler tool checks
  ownership as dismiss does. At the snooze limit it dismisses and says so.
- **Shutdown** waits for live sound threads before freeing the chime buffers (and leaks them if
  one is stuck in the audio device).
- **Rings a stop left open end at startup** (#70, `end_interrupted_rings`). Only the scheduler
  thread sets `ringing`, and the sweep runs on it before anything fires (after the 30 s startup
  wait, whatever `missed_event_recovery` says), so every ringing row is a leftover. Each ends as
  its ring would have (alarm timed out, timer or reminder dismissed, task or briefing missed)
  through `scheduler_db_end_ring`, bound to its firing; an alarm, timer or reminder is announced
  as ended (a browser that reconnected stops its alarm loop) and the panels refresh; a repeating
  one gets its next occurrence. On installs from
  before #65, series stopped by the old never-ending rings resume (an UPGRADING entry says so).
- **A running task or briefing can't be dismissed** (#70). It is `ringing` while it runs and
  schedules its own next occurrence, so a dismiss by id doubled its series. `scheduler_db_dismiss`
  ends only a timer, alarm or reminder; `scheduler_db_end_ring` (the rings' own endings and the
  sweep) ends any type. The panel shows it as RUNNING NOW with no Dismiss, its banner's Close is
  local, and a briefing whose thread can't start ends as missed.
- **A failed WebUI dismiss** re-reads the row and rebroadcasts "Dismissed" only when the ring has
  ended (#70).

## 6. Decisions

1. libical is required.
2. Stored `'UTC'` migrates to unset.
3. Household telemetry stays on the house zone.
4. The memory anchor date moved with the switch.
5. Both zone dropdowns use the browser's full list.
6. The WebUI shows the user's zone, not the browser's (#70), so a user sees the times Friday
   says.
7. Stopped series resume after the startup sweep, with an UPGRADING note; no age cutoff, since
   the data can't tell an old stuck row from a long outage.

**Declined on review** (each needs someone to name a time inside the one DST gap or repeated hour
a year):
- A recurring event whose first start falls in the spring-forward gap repeats an hour late (DTSTART
  is read as an instant, so the gap's forward move sticks to the series). A full fix carries
  DTSTART's wall clock through parsing, expansion and edits.
- An instant in the second pass of the fall-back hour is written back as the first (zone-local
  fields can't name the later pass).
- `DawnTime.startOf()` takes the second midnight where clocks fell back across midnight (Gaza
  2015/2018 and similar); no current rule does.

**Not changed:** RFC 5545 §3.3.10's "ignore instances at a nonexistent local time" was corrected
by verified erratum 4271 (2015) to treat them like §3.3.5 date-times (moved forward), which is
what DAWN does and what Calendar.app and Google Calendar do.

## 7. Verification

- **Unit tests:**
  - `test_iso8601`: conversions with the process `TZ` set to another zone, both DST directions,
    Lord Howe's 30-minute change, `HH:MM` stepping a calendar day; the daemon zone from a name,
    `CET`, an unknown name and a POSIX string (both UTC), and `TZ=:<file>` as a link and as a
    copy; old names and rejected names; a zone's name surviving its first load; concurrent
    conversions; `%z` on `tz_local` output.
  - `test_scheduler_recur`: daily, weekly, weekdays, custom days, DST, snooze past midnight and
    within the fall-back hour, downtime catch-up, cancel ahead.
  - `test_auth_db`: `user_tz`, v107, v108 (snoozed and ringing rows, offset literals, day
    rotation, an empty time, a rerun).
  - `test_scheduler`: ring endings bound to their firing, snooze from ringing only, the caller's
    ringing lookup, a running briefing that a dismiss can't end but a ring's ending can.
  - `test_calendar_query_window`: a user zone different from the process zone, and a DST day.
- **ThreadSanitizer and ASan:** clean on the concurrent-conversions test.
- **`DawnTime`:** in Node under several browser zones (DST days, a skipped midnight, Lord Howe,
  +14/-11 offsets), and against a minute-by-minute scan of 18 zones over five years.
- **Live:** migrations v107 and v108 on a real database, calendar times, the turn's time line and
  the time tool, the settings dropdowns and save. With a Los Angeles user in a New York browser:
  Friday's times, timers and calendar answers, the WebUI's calendar, scheduler panel and history,
  and a live switch across tabs. An alarm left ringing across a restart (timed out, one next
  occurrence, the browser went quiet) and a running briefing in the panel.

## 8. Open

- **A Settings change to `[localization] timezone` needs a restart**, as it did before: the
  daemon's zone is resolved once at startup.
