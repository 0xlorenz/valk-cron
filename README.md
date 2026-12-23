# valk-cron

Cron expressions and a job scheduler for [Valk](https://valk-lang.dev): the next and previous
times of an expression in any time zone, zero-allocation Unix timestamp & batch APIs, and jobs
that run on them in coroutines. Purely written in Valk.

Requires Valk 0.11.0 or newer.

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

each schedule.upcoming(now) as at, i {
    if i == 5 : break
    println(at)                             // 2026-10-05T09:30:00+02:00 ...
}
each schedule.previous(now) as at, i {
    if i == 5 : break
    println(at)
}
let week_later = now.add_seconds(7 * 86_400) ! panic("range")
let total = schedule.count_between(now, week_later)
each schedule.between(now, week_later) as at {
    println(at)
}
if schedule.matches(now) : println("now is a match")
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
    let hit = schedule.matches_unix(now_s)

    // Fill a caller-supplied buffer with zero allocations (caches month day masks)
    let buf = [int]{ 0 x 64 }
    let count = schedule.next_unix_batch(now_s, buf)
    let pcount = schedule.prev_unix_batch(now_s, buf, time.zone("Europe/Amsterdam") ! panic("zone"))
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
    let scheduler = cron.Scheduler.new()   // local time zone; or Scheduler.new(zone)
    scheduler.add("*/5 * * * *", fn() { println("every five minutes") }) ! panic(E.message)

    // Per-job time zone and pre-parsed schedules
    let tokyo = time.zone("Asia/Tokyo") ! panic("zone")
    let backup_sched = cron.parse("0 3 * * *") ! panic(E.message)
    let backup = scheduler.add_schedule(backup_sched, fn() { run_backup() }, "backup", tokyo) ! panic(E.message)

    let at = backup.next_run()
    if isset(at) : println("next backup at " + at)

    let stop: atomic sync.CancelToken = sync.CancelToken.new() ! panic("init")
    signal.cancel_on_shutdown(stop) ! panic("signals")
    scheduler.run(stop) ! panic("init")    // returns after Ctrl-C and the running jobs ended
}
```

- Each run starts in a coroutine on the thread that calls `run`, at the time the schedule gives,
  so runs do not drift. A job that does heavy work can start a thread of its own.
- A job whose previous run is still busy skips the run and counts it in `skipped`; set
  `job.overlap = true` to run them side by side.
- `run` stops when the token is cancelled and waits for the runs in progress. Backward system
  clock jumps are detected and active due times are recomputed automatically.
- Jobs can be added, inspected, paused, resumed, rescheduled, manually triggered, and removed
  before or while the scheduler runs:
  - Scheduler: `add`, `add_schedule`, `get` (O(1)), `jobs`, `count`, `is_running`, `next_run`,
    `pause`, `resume`, `remove`, `pause_all`, `resume_all`, `clear`.
  - Job: `next_run`, `last_run`, `is_running`, `is_paused`, `is_removed`, `pause`, `resume`,
    `trigger`, `reschedule`, `reschedule_to`, `remove`.
- Paused jobs do not fire while paused and schedule their next run from the time they are resumed
  without replaying missed runs.
- A run that was missed because the thread was busy or the machine slept runs once, as soon as
  it can; more missed runs of the same job are dropped.

## Expressions

Five fields, `minute hour day-of-month month day-of-week`, or six with `second` in front.
Fields are separated by ASCII whitespace (`' '`, `'\t'`, `'\r'`, `'\n'`).

| | |
|---|---|
| `*` | every value |
| `5`, `1,15` | values and lists |
| `9-17`, `FRI-MON`, `22-2` | ranges; a range may wrap around |
| `*/15`, `0-30/10`, `5/15` | steps; `5/15` is `5-59/15` (and `1/2` in day-of-week is `1-6/2`) |
| `JAN`-`DEC`, `SUN`-`SAT` | names, in any case; Sunday is `0` or `7` |
| `?` | `*`, in the day fields |
| `L`, `L-3` | the last day of the month, three days before it |
| `15W`, `LW` | the weekday nearest to the 15th within the month, the last weekday |
| `5L`, `L5`, `FRIL`, `LFRI` | the last Friday of the month |
| `MON#2` | the second Monday of the month |
| `@yearly` (`@annually`), `@monthly`, `@weekly`, `@daily` (`@midnight`), `@hourly` | the usual macros |

When both day fields are restricted, a day matches either one, as in Vixie cron:
`0 0 13 * FRI` runs on the 13th and on every Friday. When one of them starts with `*` or is `?`,
a day must match both: `0 0 */2 * MON` runs on odd days that are Mondays.

A bad expression throws `cron.Error` with a message that names the problem:

```
Invalid cron expression "0 24 * * *": hour 24 is out of range 0-23
```

The variants are `syntax`, `range`, `impossible` (no date matches, as `0 0 30 2 *`) and, from
`Scheduler.add` / `Scheduler.add_schedule`, `exists` (the name is taken).

## Daylight saving time

A schedule matches wall-clock time in the zone of the time it is given.

- A time that the clocks skip does not run: `30 2 * * *` in Europe/Amsterdam has no run on the
  day summer time starts.
- A time that happens twice runs once, at its first occurrence.
- A schedule with `*` in the hour field keeps its pace through a repeated hour: `*/30 * * * *`
  runs at 02:00 and 02:30 in summer time, then again at 02:00 and 02:30 in winter time.

## Benchmarks

Chained calls via `make bench` (vs Python's croniter via `bench/croniter_bench.py`):

| Expression | `next` (UTC) | `next_unix_batch` (UTC) | `next` (Europe/Amsterdam) | `next_unix_batch` (Europe/Amsterdam) | croniter (UTC) |
|---|---|---|---|---|---|
| `*/5 * * * *` | 53 ns | 25 ns | 103 ns | 54 ns | 16.8 µs |
| `0 9 * * MON-FRI` | 66 ns | 29 ns | 355 ns | 238 ns | 22.9 µs |
| `30 2 L * *` | 54 ns | 30 ns | 349 ns | 245 ns | 33.2 µs |
| `0 0 * * L5` | 72 ns | 38 ns | 362 ns | 251 ns | — |
| `0 0 29 2 *` | 64 ns | 39 ns | 358 ns | 251 ns | 58.4 µs |
| `*/10 * * * * *` | 47 ns | 24 ns | 103 ns | 55 ns | 12.4 µs |

Parsing (`parse` / `parse_bytes` / `is_valid`) takes ~130 ns.

## Not supported

`@every`, `@reboot`, a seventh field for the year, Quartz's weekday numbers 1-7 (Sunday is 0
here), `L` alone in the day of week, `W` on a range, Jenkins' `H`, and a `CRON_TZ=` prefix (give
the scheduler or job a zone instead). The scheduler does not catch up on runs from before it
started.

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources,
`make bench` runs the benchmark and `make docs` regenerates the API documentation.
`python3 tests/crosscheck.py` (needs `pip install croniter`) regenerates
`tests/croniter-samples.valk`, the next and previous times of a thousand expressions by croniter.

## License

[MIT](LICENSE).
