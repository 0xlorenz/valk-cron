# valk-cron

Cron expressions and a job scheduler for [Valk](https://valk-lang.dev): the next and previous
times of an expression in any time zone, zero-allocation Unix timestamp & batch APIs, human-readable
descriptions, and jobs that run on them in coroutines. Purely written in Valk.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-cron
```

## Example

```rust
use cron
use valk.time

let schedule = cron.parse("30 9 * * MON-FRI") ! panic(E.message)
let zone = time.zone("Europe/Amsterdam") ! panic("Unknown zone")
let now = time.DateTime.now_in_zone(zone)

let next = schedule.next(now)               // ?DateTime, strictly after `now`, in its zone
let prev = schedule.prev(now)               // ?DateTime, strictly before `now`
let at_or_after = schedule.next_or_same(now)
let at_or_before = schedule.prev_or_same(now)
let next5 = schedule.next_n(now, 5)         // Array[DateTime]
let wait = schedule.until_next(now)         // ?Duration

println(schedule.describe())                // "At 09:30, Monday through Friday"
println(schedule.canonical())               // "30 9 * * 1-5"

each schedule.upcoming(now) as at, i {
    if i == 5 : break
    println(at)                             // 2026-10-05T09:30:00+02:00 ...
}
let week_later = now.add_seconds(7 * 86_400) ! panic("range")
let total = schedule.count_between(now, week_later)
each schedule.between(now, week_later) as at {
    println(at)
}
if schedule.matches(now) : println("now is a match")
if schedule.is_due(now) : println("due right now")
if schedule == (cron.parse("0 30 9 * * 1-5") ! panic(E.message)) : println("equivalent")
```

`next` returns the first time strictly after the one it is given, `prev` the last time strictly
before it, `next_or_same` / `prev_or_same` include the given instant, and all return `null` when
there is none within the years 1 to 9999. Times are whole seconds.

## High-Performance Zero-Allocation APIs

Alongside the ergonomic `DateTime` / `String` APIs, `valk-cron` provides safe, allocation-free
primitives for hot paths:

```rust
use cron
use valk.time

let line = "job: */5 * * * * # every 5m"
let expr_bytes = line.view(5, 11)
if cron.is_valid(expr_bytes) {              // zero heap allocations
    let schedule = cron.parse_bytes(expr_bytes) ! panic(E.message)
    let now_s = (time.unix_us() / 1_000_000).to(int)

    // Allocation-free Unix-second queries (UTC when zone is null)
    let next_s = schedule.next_unix(now_s)
    let prev_s = schedule.prev_unix(now_s)
    let wait_s = schedule.until_next_unix(now_s)
    let hit = schedule.matches_unix(now_s)
    let due = schedule.is_due_unix(now_s)
    let count = schedule.count_between_unix(now_s, now_s + 86_400)

    // Zero-allocation range iteration with `local fn` callback
    schedule.each_between_unix(now_s, now_s + 3600, fn(ts: int) bool {
        return true
    })

    // Fill a caller-supplied buffer with zero allocations (caches month day masks)
    let buf = [int]{ 0 x 64 }
    let n = schedule.next_unix_batch(now_s, buf)
    let pn = schedule.prev_unix_batch(now_s, buf, time.zone("Europe/Amsterdam") ! panic("zone"))

    // Zero-allocation formatting into any `io.Writer`
    let out = ByteBuffer.new(64)
    schedule.canonical_into(out) _
    schedule.describe_into(out) _
}
```

Expressions are bounded to 1024 bytes to prevent untrusted-input DoS, and error messages truncate
oversized inputs.

## Scheduler

```rust
use cron
use valk.signal
use valk.sync
use valk.time

fn main() {
    let scheduler = cron.Scheduler.new()   // local time zone; or Scheduler.new(zone, clock)
    scheduler.on_error = fn(job: cron.Job, err: String) {
        println("job " + job.name + " failed: " + err)
    }

    let j = scheduler.add("*/5 * * * *", fn() { println("every five minutes") }, "tick") ! panic(E.message)
    j.add_tag("ops")
    j.overlap_policy = .queue_one
    j.misfire_policy = .skip
    j.set_jitter(time.Duration.of_seconds(5))

    // Fallible, interval, and one-shot jobs
    scheduler.add_fallible("0 * * * *", fn() !cron.JobError {
        // throw .failed("reason") on failure
    }, "sync") ! panic(E.message)
    scheduler.add_interval(time.Duration.of_seconds(30), fn() {}, "heartbeat") ! panic(E.message)

    // Per-job time zone (or embed CRON_TZ= directly in the expression)
    let tokyo = time.zone("Asia/Tokyo") ! panic("zone")
    let backup_sched = cron.parse("0 3 * * *") ! panic(E.message)
    let backup = scheduler.add_schedule(backup_sched, fn() { run_backup() }, "backup", tokyo) ! panic(E.message)

    let stop: atomic sync.CancelToken = sync.CancelToken.new() ! panic("init")
    signal.cancel_on_shutdown(stop) ! panic("signals")
    // Optional drain timeout (0 waits indefinitely for in-progress runs)
    scheduler.run(stop, time.Duration.of_seconds(10)) ! panic("init")
}
```

- Each run starts in a coroutine on the thread that calls `run`, at the time the schedule gives,
  so runs do not drift. A job that does heavy work can start a thread of its own.
- **Overlap policies** (`Job.overlap_policy`): `.skip` (default, counts in `skipped`), `.allow`
  (or legacy `job.overlap = true`), and `.queue_one` (queues at most one pending run to start
  immediately after the active run finishes; further overlaps are skipped).
- **Misfire policies** (`Job.misfire_policy`, `misfire_grace`, `misfire_limit`): `.fire_once`
  (default: fires once immediately and drops additional missed runs), `.skip` (drops all missed
  runs past `misfire_grace`), and `.catch_up` (executes missed runs in order, optionally capped by
  `misfire_limit`).
- **Jitter** (`Job.jitter` / `Job.set_jitter`, `Scheduler.set_seed`): adds a random delay up to
  `jitter` per firing without drifting subsequent scheduled slots.
- **Bounded, one-shot & interval jobs**: set `job.max_runs` (`0` = unlimited), `scheduler.add_once(at, cb)`,
  or `scheduler.add_interval(duration, cb)`.
- **Tags & snapshots**: `job.add_tag`/`remove_tag`/`has_tag`, `scheduler.jobs_by_tag`/`pause_by_tag`/
  `resume_by_tag`/`remove_by_tag`, `job.info()`, `scheduler.job_info(name)`, and `scheduler.list_jobs()`.
- **Error & lifecycle hooks**: `add_fallible` / `add_schedule_fallible` (`JobError`), `Job.on_error`,
  `Scheduler.on_error`, `Scheduler.on_before_run`, and `Scheduler.on_after_run`.
- **Graceful shutdown**: `scheduler.run(stop, drain_timeout)` waits for active runs up to
  `drain_timeout` (`0` waits indefinitely); check `scheduler.active_runs()`. Backward system clock
  jumps are detected and active due times are recomputed automatically.
- **Deterministic testing**: pass a `FakeClock` (or custom `Clock`) to `Scheduler.new(zone, clock)`
  and drive due jobs with `scheduler.run_once()`.

## Expressions

Five fields (`minute hour day-of-month month day-of-week`), six with `second` in front, or seven
with `year` (`1-9999`) at the end. An optional `CRON_TZ=<zone>` or `TZ=<zone>` prefix sets the
schedule's time zone. Fields are separated by ASCII whitespace (`' '`, `'\t'`, `'\r'`, `'\n'`).

| | |
|---|---|
| `*` | every value |
| `5`, `1,15` | values and lists |
| `9-17`, `FRI-MON`, `22-2` | ranges; ranges may wrap around (except `year`) |
| `*/15`, `0-30/10`, `5/15` | steps; `5/15` is `5-59/15` (and `1/2` in day-of-week is `1-6/2`) |
| `JAN`-`DEC`, `SUN`-`SAT` | names, in any case; Sunday is `0` or `7` |
| `?` | `*`, in the day fields |
| `L`, `L-3` | the last day of the month, three days before it |
| `15W`, `LW` | the weekday nearest to the 15th within the month, the last weekday |
| `5L`, `L5`, `FRIL`, `LFRI` | the last Friday of the month |
| `MON#2` | the second Monday of the month |
| `@yearly` (`@annually`), `@monthly`, `@weekly`, `@daily` (`@midnight`), `@hourly` | standard macros |
| `@every <dur>` | fixed whole-second interval (`w`, `d`, `h`, `m`, `s`), e.g. `@every 5m`, `@every 1h30m` |
| `CRON_TZ=<zone>`, `TZ=<zone>` | prefix setting an IANA time zone on the parsed `Schedule` |

When both day fields are restricted, a day matches either one, as in Vixie cron:
`0 0 13 * FRI` runs on the 13th and on every Friday. When one of them starts with `*` or is `?`,
a day must match both: `0 0 */2 * MON` runs on odd days that are Mondays.

A bad expression throws `cron.Error` with a message that names the problem:

```
Invalid cron expression "0 24 * * *": hour 24 is out of range 0-23
```

The variants are `syntax`, `range`, `impossible` (no date matches, as `0 0 30 2 *` or
`0 0 0 29 2 * 2025`) and, from `Scheduler.add` / `Scheduler.add_schedule`, `exists` (the name is
taken).

## Daylight saving time

A schedule matches wall-clock time in its embedded `CRON_TZ=`/`TZ=` zone or the zone of the time it
is given.

- A time that the clocks skip does not run: `30 2 * * *` in Europe/Amsterdam has no run on the
  day summer time starts.
- A time that happens twice runs once, at its first occurrence.
- A schedule with `*` in the hour field keeps its pace through a repeated hour: `*/30 * * * *`
  runs at 02:00 and 02:30 in summer time, then again at 02:00 and 02:30 in winter time.
- `@every <dur>` schedules step by fixed Unix-second multiples, keeping constant real-time spacing
  across DST transitions.

## Benchmarks

Chained calls via `make bench` (vs Python's croniter via `bench/croniter_bench.py`):

| Expression | `next` (UTC) | `next_unix_batch` (UTC) | `next` (Europe/Amsterdam) | `next_unix_batch` (Europe/Amsterdam) | croniter (UTC) |
|---|---|---|---|---|---|
| `*/5 * * * *` | 53 ns | 25 ns | 106 ns | 56 ns | 16.8 µs |
| `0 9 * * MON-FRI` | 68 ns | 29 ns | 355 ns | 238 ns | 22.9 µs |
| `30 2 L * *` | 56 ns | 31 ns | 349 ns | 245 ns | 33.2 µs |
| `0 0 * * L5` | 76 ns | 41 ns | 362 ns | 251 ns | — |
| `0 0 29 2 *` | 70 ns | 47 ns | 358 ns | 251 ns | 58.4 µs |
| `*/10 * * * * *` | 47 ns | 23 ns | 103 ns | 55 ns | 12.4 µs |

Parsing (`parse` / `parse_bytes` / `is_valid`) takes ~130–150 ns.

## Not supported

`@reboot`, Quartz's weekday numbers 1-7 (Sunday is 0 here), `L` alone in the day of week, `W` on
a range, and Jenkins' `H`. The scheduler does not catch up on runs from before it started.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources,
`make bench` runs the benchmark and `make docs` regenerates the API documentation.
`python3 tests/crosscheck.py` (needs `pip install croniter`) regenerates
`tests/croniter-samples.valk`, the next and previous times of a thousand expressions by croniter.

## License

[MIT](LICENSE).
