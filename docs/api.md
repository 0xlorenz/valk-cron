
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

## Classes for 'main'

```js
// The times a schedule matches between two bounds inclusive, from `Schedule.between`, for `each`.
+ class Between {
    // Returns the next matching time within the range; throws `end` once past the upper bound.
    + fn _each_next(index: uint) DateTime !IterError
}
```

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

```js
// The times a schedule matches before a start, latest first, from `Schedule.previous`, for `each`.
+ class Previous {
    // Returns the previous time; throws `end` before the year 1.
    + fn _each_next(index: uint) DateTime !IterError
}
```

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

```js
// The times a schedule matches after a start, from `Schedule.upcoming`, for `each`.
+ class Upcoming {
    // Returns the next time; throws `end` after the last one before the year 10000.
    + fn _each_next(index: uint) DateTime !IterError
}
```
