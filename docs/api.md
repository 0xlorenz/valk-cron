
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

## Functions for 'main'

```js
// Returns whether `expression` is a valid, matchable cron expression without heap allocations (for expressions without a `CRON_TZ=`/`TZ=` prefix and with at most 16 year ranges).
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
// A time source for `Scheduler`, enabling deterministic testing with a fake clock.
+ interface Clock {
    // Returns the current time in Unix microseconds.
    + fn now_us() int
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

```js
// Error type thrown by fallible scheduler jobs (`Scheduler.add_fallible`).
+ union JobError {
    failed(String)

    + get message: String
    + fn to_string() String
}
```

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

```js
// The times a schedule matches after a start, from `Schedule.upcoming`, for `each`.
+ class Upcoming {
    // Returns the next time; throws `end` after the last one before the year 10000.
    + fn _each_next(index: uint) DateTime !IterError
}
```
