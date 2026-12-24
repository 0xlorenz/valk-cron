
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Controls what happens when a job's scheduled run time was missed by more than `Job.misfire_grace`.
+ enum MisfirePolicy { fire_once, skip, catch_up }
// Controls what happens when a job becomes due while a previous run is still active.
+ enum OverlapPolicy { skip, allow, queue_one }
```

### MisfirePolicy

Controls what happens when a job's scheduled run time was missed by more than `Job.misfire_grace`.

### OverlapPolicy

Controls what happens when a job becomes due while a previous run is still active.

## Functions for 'main'

```js
// Returns whether `expression` is a valid, matchable cron expression without heap allocations (for expressions without a `CRON_TZ=`/`TZ=` prefix and with at most 16 year ranges).
+ fn is_valid(expression: local &[u8]) bool
// Parses a cron expression.
+ fn parse(expression: String) Schedule !Error
// Parses a cron expression directly from a byte slice without intermediate string allocations.
+ fn parse_bytes(expression: local &[u8]) Schedule !Error
```

### is_valid

Returns whether `expression` is a valid, matchable cron expression without heap allocations
(for expressions without a `CRON_TZ=`/`TZ=` prefix and with at most 16 year ranges).

### parse

Parses a cron expression.

Five fields are `minute hour day-of-month month day-of-week`; six put `second` first; seven
add `year` (1-9999) at the end. An optional `CRON_TZ=<zone>` or `TZ=<zone>` prefix sets the
schedule's time zone. A field is a list of items split by `,`: `*`, a value, a range `1-5`,
and either with a step, `*/15` or `0-30/10`; `5/15` means `5-59/15`. Months and weekdays also
take names (`JAN`, `MON`), weekdays run from 0 (Sunday) to 7 (Sunday again), and a range may
wrap around, as in `FRI-MON`. `?` is `*` for the day fields.

The day of the month also takes `L` (the last day), `L-3` (three days before it), `15W` (the
weekday nearest to the 15th, within the month) and `LW` (the last weekday). The day of the
week takes `5L` or `L5` (the last Friday) and `MON#2` (the second Monday).

When both day fields are restricted a day matches either one, as in Vixie cron; when one
of them starts with `*` or is `?`, a day must match both. The macros `@yearly` (`@annually`),
`@monthly`, `@weekly`, `@daily` (`@midnight`), `@hourly`, and `@every <duration>` (e.g.
`@every 5m`, `@every 1h30m`) are supported. Standard ASCII whitespace (`' '`, `'\t'`, `'\r'`,
`'\n'`) separates fields.

Throws `syntax` or `range` with a message that names the problem, and `impossible` for an
expression no date can match, such as `0 0 30 2 *`. Expressions longer than 1024 bytes are
rejected with `syntax`.

### parse_bytes

Parses a cron expression directly from a byte slice without intermediate string allocations.

Follows the exact same grammar, limits, and error rules as `parse`.

## Classes for 'main'

```js
// The times a schedule matches between two bounds inclusive, from `Schedule.between`, for `each`.
+ class Between {
    // Returns the next matching time within the range; throws `end` once past the upper bound.
    + fn _each_next(index: uint) DateTime !IterError
}
```

### Between

The times a schedule matches between two bounds inclusive, from `Schedule.between`, for `each`.

#### _each_next

Returns the next matching time within the range; throws `end` once past the upper bound.

```js
// A time source for `Scheduler`, enabling deterministic testing with a fake clock.
+ interface Clock {
    // Returns the current time in Unix microseconds.
    + fn now_us() int
}
```

### Clock

A time source for `Scheduler`, enabling deterministic testing with a fake clock.

#### now_us

Returns the current time in Unix microseconds.

```js
// Thrown for a cron expression that cannot be used, and by `Scheduler.add`.
+ union Error {
    syntax(String)
    range(String)
    impossible(String)
    exists(String)

    + get message: String
    + fn to_string() String
}
```

### Error

Thrown for a cron expression that cannot be used, and by `Scheduler.add`.

- `syntax(message)`: the text is not a cron expression: a wrong number of fields, an unknown
  name or macro, or a character that does not belong.
- `range(message)`: a value is outside its field, such as hour `24` or step `0`.
- `impossible(message)`: the expression reads, but no date ever matches it, such as
  `0 0 30 2 *`.
- `exists(message)`: `Scheduler.add` was given a name that another job already has.

`message` says what is wrong and quotes the expression.

```js
// A manually controlled `Clock` for deterministic scheduler testing.
+ class FakeClock is Clock {
    // Advances (or rewinds, if negative) the clock by `duration`.
    + fn advance(duration: Duration) void
    // Advances (or rewinds, if negative) the clock by `seconds`.
    + fn advance_seconds(seconds: int) void
    // Creates a fake clock initialized to `seconds` since Unix epoch.
    + static fn from_unix_seconds(seconds: int) FakeClock
    // Creates a fake clock initialized to `at`.
    + static fn new(at: DateTime) FakeClock
    // Returns the fake clock's current time in Unix microseconds.
    + fn now_us() int
    // Sets the clock to `at`.
    + fn set(at: DateTime) void
    // Sets the clock to `seconds` since Unix epoch.
    + fn set_unix_seconds(seconds: int) void
}
```

### FakeClock

A manually controlled `Clock` for deterministic scheduler testing.

#### advance

Advances (or rewinds, if negative) the clock by `duration`.

#### advance_seconds

Advances (or rewinds, if negative) the clock by `seconds`.

#### from_unix_seconds

Creates a fake clock initialized to `seconds` since Unix epoch.

#### new

Creates a fake clock initialized to `at`.

#### now_us

Returns the fake clock's current time in Unix microseconds.

#### set

Sets the clock to `at`.

#### set_unix_seconds

Sets the clock to `seconds` since Unix epoch.

```js
// A job of a `Scheduler`, from `Scheduler.add`, `Scheduler.add_schedule`, `Scheduler.add_fallible`, `Scheduler.add_interval`, or `Scheduler.add_once`.
+ class Job {
    // How many fallible runs returned an error.
    ~ errors: uint
    // Random delay up to this duration added to each firing without drifting the schedule.
    + jitter: Duration
    // The duration of the most recent completed run, or `null` if none has finished yet.
    ~ last_duration: ?Duration
    // The error message from the most recent run, or `null` if it succeeded or has not run.
    ~ last_error: ?String
    // Maximum number of runs before the job stops firing (`0` means unlimited).
    + max_runs: uint
    // Grace window before a late run counts as a misfire (default 1 second).
    + misfire_grace: Duration
    // Maximum number of missed runs executed per catch-up burst (`0` means unlimited).
    + misfire_limit: uint
    // Policy when a run is missed by more than `misfire_grace` (`fire_once`, `skip`, or `catch_up`).
    + misfire_policy: MisfirePolicy
    // How many scheduled occurrences were counted as misfired.
    ~ misfired: uint
    // The name given to `add`, or an empty string.
    ~ name: String
    // Optional per-job hook called when a fallible job returns an error.
    + on_error: ?fn(Job, String)()
    // Whether a run may start while the previous one is still busy. Off by default: such a run is skipped and counted in `skipped`. Prefer `overlap_policy` for `queue_one`.
    + overlap: bool
    // Policy when a run becomes due while a previous run is still active (`skip`, `allow`, or `queue_one`).
    + overlap_policy: OverlapPolicy
    // Whether the job is paused. Paused jobs do not start new runs until resumed.
    ~ paused: bool
    // How many runs have started.
    ~ runs: uint
    // The schedule the job runs on.
    ~ schedule: Schedule
    // How many runs were skipped because the previous one was still busy.
    ~ skipped: uint
    // Tags attached to this job.
    ~ tags: Array[String]
    // The time zone this job's schedule is evaluated in.
    ~ zone: Zone

    // Attaches `tag` to this job (ignored if empty or already present).
    + fn add_tag(tag: String) void
    // Returns whether this job carries `tag`.
    + fn has_tag(tag: local &[u8]) bool
    // Returns an immutable `JobInfo` snapshot of this job's current state.
    + fn info() JobInfo
    // Returns whether the job has no future runs (removed, reached `max_runs`, or schedule exhausted).
    + fn is_done() bool
    // Returns whether the job is currently paused.
    + fn is_paused() bool
    // Returns whether the job has been removed from its scheduler.
    + fn is_removed() bool
    // Returns whether a run of the job is in progress.
    + fn is_running() bool
    // Returns when the job last started running, in the job's zone, or `null` if it has not started yet.
    + fn last_run() ?DateTime
    // Returns when the job runs next, in the job's zone; `null` once it was removed, while paused, after reaching `max_runs`, or when its schedule has no more times.
    + fn next_run() ?DateTime
    // Pauses the job so no new runs start until `resume` is called. A run in progress finishes.
    + fn pause() void
    // Removes the job from its scheduler. A run in progress finishes.
    + fn remove() void
    // Removes `tag` from this job; returns `true` if it was present.
    + fn remove_tag(tag: local &[u8]) bool
    // Replaces the job's schedule with a newly parsed `expression` and recomputes its next run.
    + fn reschedule(expression: String) void !Error
    // Replaces the job's schedule with an already-parsed `Schedule` and recomputes its next run.
    + fn reschedule_to(schedule: Schedule) void
    // Resumes a paused job, computing its next run from now without replaying missed runs.
    + fn resume() void
    // Updates the job's jitter duration, resamples jitter for the pending due time, and wakes the scheduler.
    + fn set_jitter(jitter: Duration) void
    // Triggers an immediate manual run of the job in a coroutine, respecting its overlap policy and `max_runs`.
    + fn trigger() bool
}
```

### Job

A job of a `Scheduler`, from `Scheduler.add`, `Scheduler.add_schedule`, `Scheduler.add_fallible`,
`Scheduler.add_interval`, or `Scheduler.add_once`.

#### errors

How many fallible runs returned an error.

#### jitter

Random delay up to this duration added to each firing without drifting the schedule.

#### last_duration

The duration of the most recent completed run, or `null` if none has finished yet.

#### last_error

The error message from the most recent run, or `null` if it succeeded or has not run.

#### max_runs

Maximum number of runs before the job stops firing (`0` means unlimited).

#### misfire_grace

Grace window before a late run counts as a misfire (default 1 second).

#### misfire_limit

Maximum number of missed runs executed per catch-up burst (`0` means unlimited).

#### misfire_policy

Policy when a run is missed by more than `misfire_grace` (`fire_once`, `skip`, or `catch_up`).

#### misfired

How many scheduled occurrences were counted as misfired.

#### name

The name given to `add`, or an empty string.

#### on_error

Optional per-job hook called when a fallible job returns an error.

#### overlap

Whether a run may start while the previous one is still busy. Off by default: such a
run is skipped and counted in `skipped`. Prefer `overlap_policy` for `queue_one`.

#### overlap_policy

Policy when a run becomes due while a previous run is still active (`skip`, `allow`, or `queue_one`).

#### paused

Whether the job is paused. Paused jobs do not start new runs until resumed.

#### runs

How many runs have started.

#### schedule

The schedule the job runs on.

#### skipped

How many runs were skipped because the previous one was still busy.

#### tags

Tags attached to this job.

#### zone

The time zone this job's schedule is evaluated in.

#### add_tag

Attaches `tag` to this job (ignored if empty or already present).

#### has_tag

Returns whether this job carries `tag`.

#### info

Returns an immutable `JobInfo` snapshot of this job's current state.

#### is_done

Returns whether the job has no future runs (removed, reached `max_runs`, or schedule exhausted).

#### is_paused

Returns whether the job is currently paused.

#### is_removed

Returns whether the job has been removed from its scheduler.

#### is_running

Returns whether a run of the job is in progress.

#### last_run

Returns when the job last started running, in the job's zone, or `null` if it has not
started yet.

#### next_run

Returns when the job runs next, in the job's zone; `null` once it was removed,
while paused, after reaching `max_runs`, or when its schedule has no more times.

#### pause

Pauses the job so no new runs start until `resume` is called. A run in progress finishes.

#### remove

Removes the job from its scheduler. A run in progress finishes.

#### remove_tag

Removes `tag` from this job; returns `true` if it was present.

#### reschedule

Replaces the job's schedule with a newly parsed `expression` and recomputes its next run.

Throws the errors of `cron.parse` without modifying the job if `expression` is invalid.

#### reschedule_to

Replaces the job's schedule with an already-parsed `Schedule` and recomputes its next run.

#### resume

Resumes a paused job, computing its next run from now without replaying missed runs.

#### set_jitter

Updates the job's jitter duration, resamples jitter for the pending due time, and wakes the scheduler.

#### trigger

Triggers an immediate manual run of the job in a coroutine, respecting its overlap policy
and `max_runs`.

Returns `true` if a run started immediately, or `false` if the job was removed, exhausted
`max_runs`, queued (under `OverlapPolicy.queue_one`), or skipped because a previous run is
still active. Does not alter the job's next scheduled run or paused state.

```js
// Error type thrown by fallible scheduler jobs (`Scheduler.add_fallible`).
+ union JobError {
    failed(String)

    + get message: String
    + fn to_string() String
}
```

### JobError

Error type thrown by fallible scheduler jobs (`Scheduler.add_fallible`).

```js
// An immutable snapshot of a job's configuration, schedule, and runtime counters.
+ struct JobInfo {
    + errors: uint
    + expression: String
    + jitter: Duration
    + last_duration: ?Duration
    + last_error: ?String
    + last_run: ?DateTime
    + max_runs: uint
    + misfire_policy: MisfirePolicy
    + misfired: uint
    + name: String
    + next_run: ?DateTime
    + overlap_policy: OverlapPolicy
    + paused: bool
    + removed: bool
    + running: bool
    + runs: uint
    + skipped: uint
    + tags: Array[String]
    + zone: Zone
}
```

### JobInfo

An immutable snapshot of a job's configuration, schedule, and runtime counters.

```js
// The times a schedule matches before a start, latest first, from `Schedule.previous`, for `each`.
+ class Previous {
    // Returns the previous time; throws `end` before the year 1.
    + fn _each_next(index: uint) DateTime !IterError
}
```

### Previous

The times a schedule matches before a start, latest first, from `Schedule.previous`, for `each`.

#### _each_next

Returns the previous time; throws `end` before the year 1.

```js
// A parsed cron expression: the times it matches, and the next and previous ones.
+ class Schedule {
    // The expression the schedule was parsed from.
    ~+ expression: String
    // The time zone embedded via `CRON_TZ=` or `TZ=`, or `null` when none was specified.
    ~+ zone: ?Zone

    // Returns the matching times between `from` and `to` inclusive (`from <= at <= to`), in the schedule's zone or the zone of `from`, for `each`.
    + fn between(from: DateTime, to: DateTime) Between
    // Returns the normalized canonical cron expression string (round-trips through `cron.parse`).
    + fn canonical() String
    // Writes the normalized canonical cron expression to `out` without heap allocations and returns the number of bytes written.
    + fn canonical_into(out: Writer) uint !io:IoError
    // Returns how many times the schedule matches between `from` and `to` inclusive, in the schedule's zone or the zone of `from`.
    + fn count_between(from: DateTime, to: DateTime) uint
    // Returns how many times the schedule matches in `[from_unix_sec, to_unix_sec]` inclusive without heap allocations.
    + fn count_between_unix(from_unix_sec: int, to_unix_sec: int, zone: ?Zone (null)) uint
    // Returns a human-readable English description of the schedule.
    + fn describe() String
    // Writes a human-readable English description of the schedule to `out` without heap allocations and returns the number of bytes written.
    + fn describe_into(out: Writer) uint !io:IoError
    // Visits each matching Unix second in `[from_unix_sec, to_unix_sec]` inclusive without heap allocations, invoking `visit(unix_sec)` for each match. Stops early when `visit` returns `false`. Returns the number of matches visited.
    + fn each_between_unix(from_unix_sec: int, to_unix_sec: int, visit: local fn(int)(bool), zone: ?Zone (null)) uint
    // Returns whether this schedule matches the exact same set of wall-clock times as `other`.
    + fn equals(other: Schedule) bool
    // Returns the interval duration for an `@every <duration>` schedule, or `null` for standard cron field schedules.
    + fn interval() ?Duration
    // Returns whether the schedule is due at `at`.
    + fn is_due(at: DateTime, since: ?DateTime (null)) bool
    // Zero-allocation Unix-second version of `is_due`.
    + fn is_due_unix(unix_sec: int, since_unix_sec: ?int (null), zone: ?Zone (null)) bool
    // Returns whether the wall-clock time of `at`, to the second, matches the schedule.
    + fn matches(at: DateTime) bool
    // Returns whether the wall-clock time of `unix_sec` in `zone` (schedule's zone or UTC when `null`) matches.
    + fn matches_unix(unix_sec: int, zone: ?Zone (null)) bool
    // Returns the first time strictly after `after` that the schedule matches, in the schedule's zone (when set via `CRON_TZ=`/`TZ=`) or the zone of `after`.
    + fn next(after: DateTime) ?DateTime
    // Returns up to `count` consecutive matching times strictly after `after`, in chronological order.
    + fn next_n(after: DateTime, count: uint) Array[DateTime]
    // Returns the first time at or after `at` that the schedule matches, in the schedule's zone or the zone of `at`.
    + fn next_or_same(at: DateTime) ?DateTime
    // Returns the first Unix second strictly after `after_unix_sec` that the schedule matches.
    + fn next_unix(after_unix_sec: int, zone: ?Zone (null)) ?int
    // Fills `out` with up to `out.length` consecutive matching Unix seconds strictly after `after_unix_sec`, in chronological order, and returns the number of timestamps written.
    + fn next_unix_batch(after_unix_sec: int, out: local mut &[int], zone: ?Zone (null)) uint
    // Returns the last time strictly before `before` that the schedule matches, in the schedule's zone or the zone of `before`.
    + fn prev(before: DateTime) ?DateTime
    // Returns up to `count` consecutive matching times strictly before `before`, latest first.
    + fn prev_n(before: DateTime, count: uint) Array[DateTime]
    // Returns the last time at or before `at` that the schedule matches, in the schedule's zone or the zone of `at`.
    + fn prev_or_same(at: DateTime) ?DateTime
    // Returns the last Unix second strictly before `before_unix_sec` that the schedule matches.
    + fn prev_unix(before_unix_sec: int, zone: ?Zone (null)) ?int
    // Fills `out` with up to `out.length` consecutive matching Unix seconds strictly before `before_unix_sec`, latest first, and returns the number of timestamps written.
    + fn prev_unix_batch(before_unix_sec: int, out: local mut &[int], zone: ?Zone (null)) uint
    // Returns the times strictly before `before`, latest first, for `each`. They run back to the year 1, so `break` out.
    + fn previous(before: DateTime) Previous
    // Returns the original expression text.
    + fn to_string() String
    // Returns the duration until the next matching time strictly after `from`, or `null` when there is none before the year 10000.
    + fn until_next(from: DateTime) ?Duration
    // Returns the number of seconds until the next matching Unix second strictly after `from_unix_sec`, or `null` when there is none before the year 10000.
    + fn until_next_unix(from_unix_sec: int, zone: ?Zone (null)) ?int
    // Returns the times strictly after `after`, in order, for `each`. They run up to the year 9999, so `break` out.
    + fn upcoming(after: DateTime) Upcoming
}
```

### Schedule

A parsed cron expression: the times it matches, and the next and previous ones.

Make one with `cron.parse` or `cron.parse_bytes`. A schedule matches wall-clock times, so
`next` and `prev` work in the schedule's `zone` (if parsed with `CRON_TZ=`/`TZ=`) or the time
zone of the `DateTime` they are given:

```valk
let schedule = cron.parse("30 9 * * MON-FRI") ! panic(E.message)
let zone = time.zone("Europe/Amsterdam") ! panic("no zone")
let at = schedule.next(time.DateTime.now_in_zone(zone))
```

For allocation-free hot paths, use `next_unix`, `prev_unix`, `matches_unix`,
`next_unix_batch`, `prev_unix_batch`, `count_between_unix`, and `each_between_unix` with Unix
seconds directly.

Around daylight saving changes a time that the clocks skip does not run, and a time that
happens twice runs once, at its first occurrence. A schedule that runs every hour (`*` in
the hour field) keeps running at its minutes through both passes of a repeated hour.
`@every <duration>` schedules fire at whole-second multiples of the interval since Unix epoch,
unaffected by DST transitions.

#### expression

The expression the schedule was parsed from.

#### zone

The time zone embedded via `CRON_TZ=` or `TZ=`, or `null` when none was specified.

#### between

Returns the matching times between `from` and `to` inclusive (`from <= at <= to`), in the
schedule's zone or the zone of `from`, for `each`.

Yields nothing when `from` is after `to`.

#### canonical

Returns the normalized canonical cron expression string (round-trips through `cron.parse`).

#### canonical_into

Writes the normalized canonical cron expression to `out` without heap allocations and
returns the number of bytes written.

#### count_between

Returns how many times the schedule matches between `from` and `to` inclusive, in the
schedule's zone or the zone of `from`.

#### count_between_unix

Returns how many times the schedule matches in `[from_unix_sec, to_unix_sec]` inclusive
without heap allocations.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC.

#### describe

Returns a human-readable English description of the schedule.

#### describe_into

Writes a human-readable English description of the schedule to `out` without heap
allocations and returns the number of bytes written.

#### each_between_unix

Visits each matching Unix second in `[from_unix_sec, to_unix_sec]` inclusive without heap
allocations, invoking `visit(unix_sec)` for each match. Stops early when `visit` returns
`false`. Returns the number of matches visited.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC.

#### equals

Returns whether this schedule matches the exact same set of wall-clock times as `other`.

Structural equivalence is checked rather than expression spelling, so `@hourly` equals
`0 * * * *` and `0 0 * * 7` equals `0 0 ? * SUN`.

#### interval

Returns the interval duration for an `@every <duration>` schedule, or `null` for standard
cron field schedules.

#### is_due

Returns whether the schedule is due at `at`.

When `since` is `null`, returns `true` if `at` (to the second) is an actual firing instant
(respecting DST fall-back deduplication). When `since` is given, returns `true` if at least
one scheduled firing occurred strictly after `since` and at or before `at`.

#### is_due_unix

Zero-allocation Unix-second version of `is_due`.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC.

#### matches

Returns whether the wall-clock time of `at`, to the second, matches the schedule.

#### matches_unix

Returns whether the wall-clock time of `unix_sec` in `zone` (schedule's zone or UTC when
`null`) matches.

Performs no heap allocations; returns `false` outside years 1 to 9999.

#### next

Returns the first time strictly after `after` that the schedule matches, in the schedule's
zone (when set via `CRON_TZ=`/`TZ=`) or the zone of `after`.

Times are whole seconds; `null` when there is none before the year 10000.

#### next_n

Returns up to `count` consecutive matching times strictly after `after`, in chronological
order.

#### next_or_same

Returns the first time at or after `at` that the schedule matches, in the schedule's zone
or the zone of `at`.

Whole seconds are compared against `at` (so `12:00:00.000001` is after `12:00:00`);
returns `null` when there is none before the year 10000.

#### next_unix

Returns the first Unix second strictly after `after_unix_sec` that the schedule matches.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC. Performs no
heap allocations; returns `null` when there is no matching time before the year 10000.

#### next_unix_batch

Fills `out` with up to `out.length` consecutive matching Unix seconds strictly after
`after_unix_sec`, in chronological order, and returns the number of timestamps written.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC. Performs
zero heap allocations and caches month day masks across entries.

#### prev

Returns the last time strictly before `before` that the schedule matches, in the schedule's
zone or the zone of `before`.

`null` when there is none after the year 1.

#### prev_n

Returns up to `count` consecutive matching times strictly before `before`, latest first.

#### prev_or_same

Returns the last time at or before `at` that the schedule matches, in the schedule's zone
or the zone of `at`.

`null` when there is none after the year 1.

#### prev_unix

Returns the last Unix second strictly before `before_unix_sec` that the schedule matches.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC. Performs no
heap allocations; returns `null` when there is no matching time in or after year 1.

#### prev_unix_batch

Fills `out` with up to `out.length` consecutive matching Unix seconds strictly before
`before_unix_sec`, latest first, and returns the number of timestamps written.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC. Performs
zero heap allocations and caches month day masks across entries.

#### previous

Returns the times strictly before `before`, latest first, for `each`. They run back to the
year 1, so `break` out.

#### to_string

Returns the original expression text.

#### until_next

Returns the duration until the next matching time strictly after `from`, or `null` when
there is none before the year 10000.

#### until_next_unix

Returns the number of seconds until the next matching Unix second strictly after
`from_unix_sec`, or `null` when there is none before the year 10000.

Uses `zone` when given, otherwise the schedule's `CRON_TZ=`/`TZ=` zone, or UTC.

#### upcoming

Returns the times strictly after `after`, in order, for `each`. They run up to the year
9999, so `break` out.

```valk
each schedule.upcoming(time.DateTime.now()) as at, i {
    if i == 5 : break
    println(at)
}
```

```js
// Runs jobs on cron schedules, each run in a coroutine on the thread that calls `run`.
+ class Scheduler {
    // Optional hook called right after each job execution finishes, with its duration.
    + on_after_run: ?fn(Job, Duration)()
    // Optional hook called right before each job execution starts.
    + on_before_run: ?fn(Job)()
    // Optional hook called when a fallible job returns an error.
    + on_error: ?fn(Job, String)()
    // The default zone the schedules are read in.
    ~ zone: Zone

    // Returns the number of job runs currently executing.
    + fn active_runs() uint
    // Adds a job that calls `callback` at the times of `expression` (see `cron.parse`).
    + fn add(expression: String, callback: fn()(), name: String (""), zone: ?Zone (null)) Job !Error
    // Adds a fallible job that may throw a `JobError`; errors increment `Job.errors`, update `Job.last_error`, and invoke `Job.on_error` / `Scheduler.on_error`.
    + fn add_fallible(expression: String, callback: fn()(!JobError), name: String (""), zone: ?Zone (null)) Job !Error
    // Adds a fixed-interval job that runs every `interval` (minimum 1 second, whole seconds).
    + fn add_interval(interval: Duration, callback: fn()(), name: String (""), zone: ?Zone (null)) Job !Error
    // Adds a one-shot job that executes once at `at` (to the second, in `at`'s zone).
    + fn add_once(at: DateTime, callback: fn()(), name: String ("")) Job !Error
    // Adds a job using an already-parsed `Schedule` without re-parsing an expression.
    + fn add_schedule(schedule: Schedule, callback: fn()(), name: String (""), zone: ?Zone (null)) Job !Error
    // Adds a fallible job using an already-parsed `Schedule`.
    + fn add_schedule_fallible(schedule: Schedule, callback: fn()(!JobError), name: String (""), zone: ?Zone (null)) Job !Error
    // Removes all jobs from the scheduler. Runs in progress finish.
    + fn clear() void
    // Returns the number of active (non-removed) jobs in this scheduler.
    + fn count() uint
    // Returns the job called `name`, or `null`. Always returns `null` for an empty `name`.
    + fn get(name: String) ?Job
    // Returns whether `run` is currently active on this scheduler.
    + fn is_running() bool
    // Returns an immutable `JobInfo` snapshot for the job called `name`, or `null`.
    + fn job_info(name: String) ?JobInfo
    // Returns a snapshot array of all active (non-removed) jobs in this scheduler.
    + fn jobs() Array[Job]
    // Returns all active (non-removed) jobs carrying `tag`.
    + fn jobs_by_tag(tag: local &[u8]) Array[Job]
    // Returns immutable `JobInfo` snapshots for all active (non-removed) jobs.
    + fn list_jobs() Array[JobInfo]
    // Returns a scheduler that reads its schedules in `zone` (by default `time.local_zone()`) and reads time from `clock` (by default the system clock).
    + static fn new(zone: ?Zone (null), clock: ?Clock (null)) Scheduler
    // Returns the earliest next scheduled run across all active, unpaused jobs (in that job's zone), or `null` when no job has a future run.
    + fn next_run() ?DateTime
    // Pauses the job called `name`; returns false when there is none. A run in progress finishes.
    + fn pause(name: String) bool
    // Pauses all active jobs. Runs in progress finish.
    + fn pause_all() void
    // Pauses all active jobs carrying `tag` and returns how many jobs were paused.
    + fn pause_by_tag(tag: local &[u8]) uint
    // Removes the job called `name`; returns false when there is none. A run in progress finishes.
    + fn remove(name: String) bool
    // Removes all active jobs carrying `tag` and returns how many jobs were removed.
    + fn remove_by_tag(tag: local &[u8]) uint
    // Resumes the job called `name`; returns false when there is none.
    + fn resume(name: String) bool
    // Resumes all paused active jobs without replaying missed runs.
    + fn resume_all() void
    // Resumes all paused active jobs carrying `tag` and returns how many jobs were resumed.
    + fn resume_by_tag(tag: local &[u8]) uint
    // Runs the jobs until `stop` is cancelled, then waits for the runs in progress to finish (up to `drain_timeout`; `0` waits indefinitely).
    + fn run(stop: CancelToken, drain_timeout: Duration (time.Duration.of_seconds(0))) void !sync:SyncError
    // Evaluates all active, unpaused jobs against the scheduler's current clock and fires any that are due, returning the number of runs started.
    + fn run_once(wait: bool (true)) uint
    // Seeds the scheduler's pseudo-random generator used for job jitter, making jitter deterministic for testing.
    + fn set_seed(seed: u64) void
    // Triggers an immediate manual run of the job called `name`, respecting its overlap policy. Returns `true` if a run started immediately.
    + fn trigger(name: String) bool
}
```

### Scheduler

Runs jobs on cron schedules, each run in a coroutine on the thread that calls `run`.

```valk
let scheduler = cron.Scheduler.new()
scheduler.add("*/5 * * * *", fn() { println("every five minutes") }) ! panic(E.message)
let stop: atomic sync.CancelToken = sync.CancelToken.new() ! panic("init")
scheduler.run(stop) ! panic("init")
```

Times follow each job's zone, defaulting to the schedule's `CRON_TZ=`/`TZ=` zone or the
scheduler's zone (the local one unless another is given). Each run is due at a time the
schedule gives, not a fixed interval after the previous run, so the runs do not drift.
Use a scheduler from one thread; a job that does heavy work can start a thread of its own.

#### on_after_run

Optional hook called right after each job execution finishes, with its duration.

#### on_before_run

Optional hook called right before each job execution starts.

#### on_error

Optional hook called when a fallible job returns an error.

#### zone

The default zone the schedules are read in.

#### active_runs

Returns the number of job runs currently executing.

#### add

Adds a job that calls `callback` at the times of `expression` (see `cron.parse`).

Jobs can be added before and while the scheduler runs. A `name` lets `remove`, `pause`,
`resume`, `trigger`, `job_info`, and `get` find the job in O(1); throws `exists` when
another job has it, and the errors of `parse`. Pass `zone` to override the schedule's and
scheduler's default time zone for this job.

#### add_fallible

Adds a fallible job that may throw a `JobError`; errors increment `Job.errors`, update
`Job.last_error`, and invoke `Job.on_error` / `Scheduler.on_error`.

#### add_interval

Adds a fixed-interval job that runs every `interval` (minimum 1 second, whole seconds).

#### add_once

Adds a one-shot job that executes once at `at` (to the second, in `at`'s zone).

#### add_schedule

Adds a job using an already-parsed `Schedule` without re-parsing an expression.

Throws `exists` when `name` is non-empty and another active job already has that name.
Pass `zone` to override the schedule's and scheduler's default time zone for this job.

#### add_schedule_fallible

Adds a fallible job using an already-parsed `Schedule`.

#### clear

Removes all jobs from the scheduler. Runs in progress finish.

#### count

Returns the number of active (non-removed) jobs in this scheduler.

#### get

Returns the job called `name`, or `null`. Always returns `null` for an empty `name`.

#### is_running

Returns whether `run` is currently active on this scheduler.

#### job_info

Returns an immutable `JobInfo` snapshot for the job called `name`, or `null`.

#### jobs

Returns a snapshot array of all active (non-removed) jobs in this scheduler.

#### jobs_by_tag

Returns all active (non-removed) jobs carrying `tag`.

#### list_jobs

Returns immutable `JobInfo` snapshots for all active (non-removed) jobs.

#### new

Returns a scheduler that reads its schedules in `zone` (by default `time.local_zone()`)
and reads time from `clock` (by default the system clock).

#### next_run

Returns the earliest next scheduled run across all active, unpaused jobs (in that job's
zone), or `null` when no job has a future run.

#### pause

Pauses the job called `name`; returns false when there is none. A run in progress
finishes.

#### pause_all

Pauses all active jobs. Runs in progress finish.

#### pause_by_tag

Pauses all active jobs carrying `tag` and returns how many jobs were paused.

#### remove

Removes the job called `name`; returns false when there is none. A run in progress
finishes.

#### remove_by_tag

Removes all active jobs carrying `tag` and returns how many jobs were removed.

#### resume

Resumes the job called `name`; returns false when there is none.

#### resume_all

Resumes all paused active jobs without replaying missed runs.

#### resume_by_tag

Resumes all paused active jobs carrying `tag` and returns how many jobs were resumed.

#### run

Runs the jobs until `stop` is cancelled, then waits for the runs in progress to finish
(up to `drain_timeout`; `0` waits indefinitely).

Called from a coroutine it only suspends that coroutine; called outside one it runs the
thread's coroutines until it returns. Throws `init` when the scheduler's wake-up channel
cannot be made.

#### run_once

Evaluates all active, unpaused jobs against the scheduler's current clock and fires any
that are due, returning the number of runs started.

When `wait` is `true` (default), runs due jobs to completion before returning (useful for
deterministic testing with `FakeClock`). When `wait` is `false`, spawns coroutines for due
jobs and returns immediately without waiting for them to finish.

#### set_seed

Seeds the scheduler's pseudo-random generator used for job jitter, making jitter
deterministic for testing.

#### trigger

Triggers an immediate manual run of the job called `name`, respecting its overlap policy.
Returns `true` if a run started immediately.

```js
// The times a schedule matches after a start, from `Schedule.upcoming`, for `each`.
+ class Upcoming {
    // Returns the next time; throws `end` after the last one before the year 10000.
    + fn _each_next(index: uint) DateTime !IterError
}
```

### Upcoming

The times a schedule matches after a start, from `Schedule.upcoming`, for `each`.

#### _each_next

Returns the next time; throws `end` after the last one before the year 10000.
