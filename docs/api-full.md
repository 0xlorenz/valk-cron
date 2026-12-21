
# Documentation

Namespaces: [main](#main)

---

# main

## Functions for 'main'

```js
// Returns whether `expression` is a valid, matchable cron expression without heap allocations.
+ fn is_valid(expression: local &[u8]) bool
// Parses a cron expression.
+ fn parse(expression: String) Schedule !Error
// Parses a cron expression directly from a byte slice without intermediate string allocations.
+ fn parse_bytes(expression: local &[u8]) Schedule !Error
```

### is_valid

Returns whether `expression` is a valid, matchable cron expression without heap allocations.

### parse

Parses a cron expression.

Five fields are `minute hour day-of-month month day-of-week`; six put `second` first. A field
is a list of items split by `,`: `*`, a value, a range `1-5`, and either with a step,
`*/15` or `0-30/10`; `5/15` means `5-59/15`. Months and weekdays also take names (`JAN`,
`MON`), weekdays run from 0 (Sunday) to 7 (Sunday again), and a range may wrap around, as in
`FRI-MON`. `?` is `*` for the day fields.

The day of the month also takes `L` (the last day), `L-3` (three days before it), `15W` (the
weekday nearest to the 15th, within the month) and `LW` (the last weekday). The day of the
week takes `5L` or `L5` (the last Friday) and `MON#2` (the second Monday).

When both day fields are restricted a day matches either one, as in Vixie cron; when one
of them starts with `*` or is `?`, a day must match both. The macros `@yearly`
(`@annually`), `@monthly`, `@weekly`, `@daily` (`@midnight`) and `@hourly` stand for their
usual expressions. Standard ASCII whitespace (`' '`, `'\t'`, `'\r'`, `'\n'`) separates fields.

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
// A job of a `Scheduler`, from `Scheduler.add` or `Scheduler.add_schedule`.
+ class Job {
    // The name given to `add`, or an empty string.
    ~ name: String
    // Whether a run may start while the previous one is still busy. Off by default: such a run is skipped and counted in `skipped`.
    + overlap: bool
    // Whether the job is paused. Paused jobs do not start new runs until resumed.
    ~ paused: bool
    // How many runs have started.
    ~ runs: uint
    // The schedule the job runs on.
    ~ schedule: Schedule
    // How many runs were skipped because the previous one was still busy.
    ~ skipped: uint
    // The time zone this job's schedule is evaluated in.
    ~ zone: Zone

    // Returns whether the job is currently paused.
    + fn is_paused() bool
    // Returns whether the job has been removed from its scheduler.
    + fn is_removed() bool
    // Returns whether a run of the job is in progress.
    + fn is_running() bool
    // Returns when the job last started running, in the job's zone, or `null` if it has not started yet.
    + fn last_run() ?DateTime
    // Returns when the job runs next, in the job's zone; `null` once it was removed, while paused, or when its schedule has no more times.
    + fn next_run() ?DateTime
    // Pauses the job so no new runs start until `resume` is called. A run in progress finishes.
    + fn pause() void
    // Removes the job from its scheduler. A run in progress finishes.
    + fn remove() void
    // Replaces the job's schedule with a newly parsed `expression` and recomputes its next run.
    + fn reschedule(expression: String) void !Error
    // Replaces the job's schedule with an already-parsed `Schedule` and recomputes its next run.
    + fn reschedule_to(schedule: Schedule) void
    // Resumes a paused job, computing its next run from now without replaying missed runs.
    + fn resume() void
    // Triggers an immediate manual run of the job in a coroutine, respecting `overlap`.
    + fn trigger() bool
}
```

### Job

A job of a `Scheduler`, from `Scheduler.add` or `Scheduler.add_schedule`.

#### name

The name given to `add`, or an empty string.

#### overlap

Whether a run may start while the previous one is still busy. Off by default: such a
run is skipped and counted in `skipped`.

#### paused

Whether the job is paused. Paused jobs do not start new runs until resumed.

#### runs

How many runs have started.

#### schedule

The schedule the job runs on.

#### skipped

How many runs were skipped because the previous one was still busy.

#### zone

The time zone this job's schedule is evaluated in.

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
while paused, or when its schedule has no more times.

#### pause

Pauses the job so no new runs start until `resume` is called. A run in progress finishes.

#### remove

Removes the job from its scheduler. A run in progress finishes.

#### reschedule

Replaces the job's schedule with a newly parsed `expression` and recomputes its next run.

Throws the errors of `cron.parse` without modifying the job if `expression` is invalid.

#### reschedule_to

Replaces the job's schedule with an already-parsed `Schedule` and recomputes its next run.

#### resume

Resumes a paused job, computing its next run from now without replaying missed runs.

#### trigger

Triggers an immediate manual run of the job in a coroutine, respecting `overlap`.

Returns `true` if a run started, or `false` if the job was removed or skipped because a
previous run is still active with `overlap == false`. Does not alter the job's next
scheduled run or paused state.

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

    // Returns the matching times between `from` and `to` inclusive (`from <= at <= to`), in the zone of `from`, for `each`.
    + fn between(from: DateTime, to: DateTime) Between
    // Returns how many times the schedule matches between `from` and `to` inclusive, in the zone of `from`.
    + fn count_between(from: DateTime, to: DateTime) uint
    // Returns whether this schedule matches the exact same set of wall-clock times as `other`.
    + fn equals(other: Schedule) bool
    // Returns whether the wall-clock time of `at`, to the second, matches the schedule.
    + fn matches(at: DateTime) bool
    // Returns whether the wall-clock time of `unix_sec` in `zone` (UTC when `null`) matches.
    + fn matches_unix(unix_sec: int, zone: ?Zone (null)) bool
    // Returns the first time strictly after `after` that the schedule matches, in the zone of `after`.
    + fn next(after: DateTime) ?DateTime
    // Returns the first time at or after `at` that the schedule matches, in the zone of `at`.
    + fn next_or_same(at: DateTime) ?DateTime
    // Returns the first Unix second strictly after `after_unix_sec` that the schedule matches.
    + fn next_unix(after_unix_sec: int, zone: ?Zone (null)) ?int
    // Fills `out` with up to `out.length` consecutive matching Unix seconds strictly after `after_unix_sec`, in chronological order, and returns the number of timestamps written.
    + fn next_unix_batch(after_unix_sec: int, out: local mut &[int], zone: ?Zone (null)) uint
    // Returns the last time strictly before `before` that the schedule matches, in the zone of `before`.
    + fn prev(before: DateTime) ?DateTime
    // Returns the last time at or before `at` that the schedule matches, in the zone of `at`.
    + fn prev_or_same(at: DateTime) ?DateTime
    // Returns the last Unix second strictly before `before_unix_sec` that the schedule matches.
    + fn prev_unix(before_unix_sec: int, zone: ?Zone (null)) ?int
    // Fills `out` with up to `out.length` consecutive matching Unix seconds strictly before `before_unix_sec`, latest first, and returns the number of timestamps written.
    + fn prev_unix_batch(before_unix_sec: int, out: local mut &[int], zone: ?Zone (null)) uint
    // Returns the times strictly before `before`, latest first, for `each`. They run back to the year 1, so `break` out.
    + fn previous(before: DateTime) Previous
    // Returns the original expression text.
    + fn to_string() String
    // Returns the times strictly after `after`, in order, for `each`. They run up to the year 9999, so `break` out.
    + fn upcoming(after: DateTime) Upcoming
}
```

### Schedule

A parsed cron expression: the times it matches, and the next and previous ones.

Make one with `cron.parse` or `cron.parse_bytes`. A schedule matches wall-clock times, so
`next` and `prev` work in the time zone of the `DateTime` they are given:

```valk
let schedule = cron.parse("30 9 * * MON-FRI") ! panic(E.message)
let zone = time.zone("Europe/Amsterdam") ! panic("no zone")
let at = schedule.next(time.DateTime.now_in_zone(zone))
```

For allocation-free hot paths, use `next_unix`, `prev_unix`, `matches_unix`,
`next_unix_batch`, and `prev_unix_batch` with Unix seconds directly.

Around daylight saving changes a time that the clocks skip does not run, and a time that
happens twice runs once, at its first occurrence. A schedule that runs every hour (`*` in
the hour field) keeps running at its minutes through both passes of a repeated hour.

#### expression

The expression the schedule was parsed from.

#### between

Returns the matching times between `from` and `to` inclusive (`from <= at <= to`), in the
zone of `from`, for `each`.

Yields nothing when `from` is after `to`.

#### count_between

Returns how many times the schedule matches between `from` and `to` inclusive, in the zone
of `from`.

#### equals

Returns whether this schedule matches the exact same set of wall-clock times as `other`.

Structural equivalence is checked rather than expression spelling, so `@hourly` equals
`0 * * * *` and `0 0 * * 7` equals `0 0 ? * SUN`.

#### matches

Returns whether the wall-clock time of `at`, to the second, matches the schedule.

#### matches_unix

Returns whether the wall-clock time of `unix_sec` in `zone` (UTC when `null`) matches.

Performs no heap allocations; returns `false` outside years 1 to 9999.

#### next

Returns the first time strictly after `after` that the schedule matches, in the zone of `after`.

Times are whole seconds; `null` when there is none before the year 10000.

#### next_or_same

Returns the first time at or after `at` that the schedule matches, in the zone of `at`.

Whole seconds are compared against `at` (so `12:00:00.000001` is after `12:00:00`);
returns `null` when there is none before the year 10000.

#### next_unix

Returns the first Unix second strictly after `after_unix_sec` that the schedule matches.

Uses UTC when `zone` is `null`. Performs no heap allocations; returns `null` when there
is no matching time before the year 10000.

#### next_unix_batch

Fills `out` with up to `out.length` consecutive matching Unix seconds strictly after
`after_unix_sec`, in chronological order, and returns the number of timestamps written.

Uses UTC when `zone` is `null`. Performs zero heap allocations and caches month day masks
across entries.

#### prev

Returns the last time strictly before `before` that the schedule matches, in the zone of `before`.

`null` when there is none after the year 1.

#### prev_or_same

Returns the last time at or before `at` that the schedule matches, in the zone of `at`.

`null` when there is none after the year 1.

#### prev_unix

Returns the last Unix second strictly before `before_unix_sec` that the schedule matches.

Uses UTC when `zone` is `null`. Performs no heap allocations; returns `null` when there
is no matching time in or after year 1.

#### prev_unix_batch

Fills `out` with up to `out.length` consecutive matching Unix seconds strictly before
`before_unix_sec`, latest first, and returns the number of timestamps written.

Uses UTC when `zone` is `null`. Performs zero heap allocations and caches month day masks
across entries.

#### previous

Returns the times strictly before `before`, latest first, for `each`. They run back to the
year 1, so `break` out.

#### to_string

Returns the original expression text.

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
    // The default zone the schedules are read in.
    ~ zone: Zone

    // Adds a job that calls `callback` at the times of `expression` (see `cron.parse`).
    + fn add(expression: String, callback: fn()(), name: String (""), zone: ?Zone (null)) Job !Error
    // Adds a job using an already-parsed `Schedule` without re-parsing an expression.
    + fn add_schedule(schedule: Schedule, callback: fn()(), name: String (""), zone: ?Zone (null)) Job !Error
    // Removes all jobs from the scheduler. Runs in progress finish.
    + fn clear() void
    // Returns the number of active (non-removed) jobs in this scheduler.
    + fn count() uint
    // Returns the job called `name`, or `null`. Always returns `null` for an empty `name`.
    + fn get(name: String) ?Job
    // Returns whether `run` is currently active on this scheduler.
    + fn is_running() bool
    // Returns a snapshot array of all active (non-removed) jobs in this scheduler.
    + fn jobs() Array[Job]
    // Returns a scheduler that reads its schedules in `zone`, by default `time.local_zone()`.
    + static fn new(zone: ?Zone (null)) Scheduler
    // Returns the earliest next scheduled run across all active, unpaused jobs (in that job's zone), or `null` when no job has a future run.
    + fn next_run() ?DateTime
    // Pauses the job called `name`; returns false when there is none. A run in progress finishes.
    + fn pause(name: String) bool
    // Pauses all active jobs. Runs in progress finish.
    + fn pause_all() void
    // Removes the job called `name`; returns false when there is none. A run in progress finishes.
    + fn remove(name: String) bool
    // Resumes the job called `name`; returns false when there is none.
    + fn resume(name: String) bool
    // Resumes all paused active jobs without replaying missed runs.
    + fn resume_all() void
    // Runs the jobs until `stop` is cancelled, then waits for the runs in progress to finish.
    + fn run(stop: CancelToken) void !sync:SyncError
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

Times follow each job's zone, defaulting to the scheduler's zone (the local one unless
another is given). Each run is due at a time the schedule gives, not a fixed interval after
the previous run, so the runs do not drift. A job whose previous run is still busy when it
is due again skips that run, unless its `overlap` is set. Use a scheduler from one thread; a
job that does heavy work can start a thread of its own.

#### zone

The default zone the schedules are read in.

#### add

Adds a job that calls `callback` at the times of `expression` (see `cron.parse`).

Jobs can be added before and while the scheduler runs. A `name` lets `remove`, `pause`,
`resume` and `get` find the job in O(1); throws `exists` when another job has it, and
the errors of `parse`. Pass `zone` to override the scheduler's default time zone for this
job.

#### add_schedule

Adds a job using an already-parsed `Schedule` without re-parsing an expression.

Throws `exists` when `name` is non-empty and another active job already has that name.
Pass `zone` to override the scheduler's default time zone for this job.

#### clear

Removes all jobs from the scheduler. Runs in progress finish.

#### count

Returns the number of active (non-removed) jobs in this scheduler.

#### get

Returns the job called `name`, or `null`. Always returns `null` for an empty `name`.

#### is_running

Returns whether `run` is currently active on this scheduler.

#### jobs

Returns a snapshot array of all active (non-removed) jobs in this scheduler.

#### new

Returns a scheduler that reads its schedules in `zone`, by default `time.local_zone()`.

#### next_run

Returns the earliest next scheduled run across all active, unpaused jobs (in that job's
zone), or `null` when no job has a future run.

#### pause

Pauses the job called `name`; returns false when there is none. A run in progress
finishes.

#### pause_all

Pauses all active jobs. Runs in progress finish.

#### remove

Removes the job called `name`; returns false when there is none. A run in progress
finishes.

#### resume

Resumes the job called `name`; returns false when there is none.

#### resume_all

Resumes all paused active jobs without replaying missed runs.

#### run

Runs the jobs until `stop` is cancelled, then waits for the runs in progress to finish.

Called from a coroutine it only suspends that coroutine; called outside one it runs the
thread's coroutines until it returns. A job whose time is missed, because the thread
was busy or asleep, runs once as soon as it can. Throws `init` when the scheduler's
wake-up channel cannot be made.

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
