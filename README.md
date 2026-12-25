# valk-cron

Fast cron expressions and a coroutine job scheduler in pure Valk — DST-aware time zones, human-readable descriptions, and zero-allocation Unix timestamp APIs.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-cron
```

## Quick start

```rust
use cron
use valk.time

let schedule = cron.parse("30 9 * * MON-FRI") ! panic(E.message)
let zone = time.zone("Europe/Amsterdam") ! panic("Unknown zone")
let now = time.DateTime.now_in_zone(zone)

let next = schedule.next(now)               // ?DateTime, strictly after `now`
let prev = schedule.prev(now)               // ?DateTime, strictly before `now`
let wait = schedule.until_next(now)         // ?Duration

println(schedule.describe())                // "At 09:30, Monday through Friday"
println(schedule.canonical())               // "30 9 * * 1-5"

each schedule.upcoming(now) as at, i {
    if i == 5 : break
    println(at)
}
```

Run recurring jobs in coroutines with `cron.Scheduler`:

```rust
use cron
use valk.signal
use valk.sync
use valk.time

let scheduler = cron.Scheduler.new()        // local time zone; or Scheduler.new(zone, clock)
let j = scheduler.add("*/5 * * * *", fn() { println("tick") }, "tick") ! panic(E.message)
j.overlap_policy = .queue_one
j.misfire_policy = .skip
j.set_jitter(time.Duration.of_seconds(5))

let stop: atomic sync.CancelToken = sync.CancelToken.new() ! panic("init")
signal.cancel_on_shutdown(stop) ! panic("signals")
scheduler.run(stop, time.Duration.of_seconds(10)) ! panic("init")
```

## Highlights

- **Full cron syntax** — 5-, 6- (seconds), and 7-field (year) expressions, `L`/`W`/`#` modifiers, standard macros (`@daily`, `@hourly`), `@every <dur>`, and inline `CRON_TZ=`/`TZ=` prefixes.
- **DST-aware time zones** — Skips nonexistent spring-forward times, fires fall-back times once, keeps `*`-hour schedules ticking through repeated hours, and preserves exact spacing for `@every`.
- **Coroutine job scheduler** — Non-drifting runs with overlap (`.skip`, `.allow`, `.queue_one`) and misfire (`.fire_once`, `.skip`, `.catch_up`) policies, jitter, tags, fallible/interval/one-shot jobs, lifecycle hooks, and graceful drain.
- **Zero-allocation hot paths** — Allocation-free `is_valid`/`parse_bytes`, Unix-second queries (`next_unix`, `prev_unix`, `each_between_unix`), cached batch fills (`next_unix_batch`), and `io.Writer` formatting (`*_into`).
- **Deterministic testing** — Inject `FakeClock` (or a custom `Clock`) into `Scheduler.new(zone, clock)` and step due jobs synchronously via `scheduler.run_once()`.
- **Nanosecond-scale performance** — ~25–75 ns per `next` / `next_unix_batch` in UTC (~130–150 ns to parse), with 1024-byte input bounds for untrusted expressions.

<details>
<summary><strong>Ergonomic vs. zero-allocation APIs</strong></summary>

| Task | Ergonomic API | Zero-Allocation API |
| :--- | :--- | :--- |
| Parse & validate | `parse(str)` | `is_valid(bytes)`, `parse_bytes(bytes)` (`local &[u8]`) |
| Single queries | `next(dt)`, `prev(dt)`, `next_or_same(dt)`, `until_next(dt)`, `matches(dt)`, `is_due(dt)` | `next_unix(s)`, `prev_unix(s)`, `until_next_unix(s)`, `matches_unix(s)`, `is_due_unix(s)` |
| Ranges & batches | `next_n(dt, n)`, `upcoming(dt)`, `between(a, b)`, `count_between(a, b)` | `next_unix_batch(s, buf)`, `prev_unix_batch(s, buf, tz)`, `each_between_unix(a, b, cb)`, `count_between_unix(a, b)` |
| Formatting | `canonical()`, `describe()` | `canonical_into(writer)`, `describe_into(writer)` |

</details>

<details>
<summary><strong>Cron syntax, DST rules & benchmarks</strong></summary>

5 fields (`min hour dom month dow`), 6 with `second` first, or 7 with `year` (`1-9999`) last:

| Syntax | Meaning |
| :--- | :--- |
| `*`, `?` | Every value (`?` in day fields) |
| `5`, `1,15`, `9-17`, `FRI-MON`, `22-2` | Values, lists, and wrap-around ranges (except `year`) |
| `*/15`, `0-30/10`, `5/15` | Steps (`5/15` = `5-59/15`; `1/2` in dow = `1-6/2`) |
| `JAN`-`DEC`, `SUN`-`SAT` | Case-insensitive names (Sunday is `0` or `7`) |
| `L`, `L-3`, `15W`, `LW` | Last day of month, offset from last, nearest/last weekday |
| `5L`, `L5`, `FRIL`, `LFRI`, `MON#2` | Last Friday / 2nd Monday of the month |
| `@yearly`/`@annually`, `@monthly`, `@weekly`, `@daily`/`@midnight`, `@hourly` | Standard macros |
| `@every <dur>`, `CRON_TZ=<zone>` / `TZ=<zone>` | Fixed whole-second interval (`w`/`d`/`h`/`m`/`s`); embedded IANA time zone |

**Day-of-month vs. day-of-week (Vixie rules):** Restricting both matches either (`0 0 13 * FRI` = 13th OR Fridays); starting either with `*` or `?` requires both (`0 0 */2 * MON`).

**Errors (`cron.Error`):** `syntax`, `range`, `impossible` (e.g. Feb 30), and `exists` (duplicate job name). **Not supported:** `@reboot`, Quartz 1–7 weekdays, standalone `L` in dow, `W` on ranges, Jenkins `H`.

**Benchmarks (`make bench` vs Python `croniter`):**

| Expression | `next` (UTC) | `next_unix_batch` (UTC) | `next` (Amsterdam) | `next_unix_batch` (Amsterdam) | `croniter` (UTC) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `*/5 * * * *` | 53 ns | 25 ns | 106 ns | 56 ns | 16.8 µs |
| `0 9 * * MON-FRI` | 68 ns | 29 ns | 355 ns | 238 ns | 22.9 µs |
| `30 2 L * *` | 56 ns | 31 ns | 349 ns | 245 ns | 33.2 µs |
| `0 0 * * L5` | 76 ns | 41 ns | 362 ns | 251 ns | — |
| `0 0 29 2 *` | 70 ns | 47 ns | 358 ns | 251 ns | 58.4 µs |
| `*/10 * * * * *` | 47 ns | 23 ns | 103 ns | 55 ns | 12.4 µs |

</details>

## Development

```sh
make test     # Run the test suite
make lint     # Lint with --deny-warnings
make example  # Run the included example
make bench    # Run benchmarks
make docs     # Regenerate docs/api.md and docs/api-full.md
```

Run `python3 tests/crosscheck.py` (requires `pip install croniter`) to regenerate `tests/croniter-samples.valk`.

## License

[MIT](LICENSE).
