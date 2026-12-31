<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-risk — Fail-closed sliding-window velocity, signed exposure & ISO-3166 risk evaluator" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Fail-closed sliding-window velocity, signed exposure &amp; ISO-3166 risk evaluator.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-100.00%25-238636?style=flat-square" alt="Mutation kill rate 100.00%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · explicit `timestamp_unix: u64` · zero IEEE-754 floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint (`{"lexicon": true}`) · **13/13** VM & `-O3` · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (**246 cases**, 17 corpus, **852 edges** observed; differential oracle + replay parity after every op) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (**36/36** killed, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_evaluate_100_checks`: **4,381.1 ns/iter** (~43.8 ns/check) · `bench_velocity_eviction_100`: **2,994.1 ns/iter** (~29.9 ns/check) |

## Features (`v0.1.0`)

- **Fail-closed policy validation (`validate_policy` / `RiskEngine.new`):** Rejects degenerate policies at construction time (`fails { Error }`), including inverted amount bounds (`min_amount_minor > max_amount_minor`), zero-valued velocity windows (`window_secs == 0`, `max_count == 0`, or `max_volume_minor == 0`), and non-canonical `blocked_countries` entries.
- **Strict ISO-3166-1 alpha-2 country validation (`is_valid_country_code`):** Requires exactly 2 uppercase ASCII letters (`'A'..='Z'`) in both `policy.blocked_countries` and `req.country`. Lowercase, whitespace-padded, empty, or malformed country codes fail closed with `RiskReason.InvalidCountryCode` and can never bypass country sanctions.
- **Fail-closed full evaluation (`RiskEngine.evaluate` / `RiskEngine.evaluate_and_record`):** Evaluates every applicable policy rule without short-circuiting past sanctions, blocklists, allowlists, velocity caps, or exposure limits — collecting every triggered [`RiskReason`](policy.blood) in deterministic canonical order without duplicates:
  - `NonMonotonicTimestamp`, `ZeroAmount`, `BelowMinAmount`, `ExceedsMaxAmount`, `BlockedAccount`, `InvalidCountryCode`, `BlockedCountry`, `CurrencyNotAllowed`, `VelocityCountExceeded`, `VelocityVolumeExceeded`, `NetExposureExceeded`, and `Overflow`.
- **Explicit monotonic clock:** Enforces `req.timestamp_unix >= engine.last_timestamp()` without ambient `.Clock` access.
- **Multi-window sliding velocity tracker:** Tracks per-account count and minor-unit volume simultaneously across arbitrary `Vec<VelocityWindow>` caps (e.g. 60s burst + 3600s hourly cap), with overflow-safe expiry (`ts + window_secs <= now_unix`) and amortized O(1) queue eviction + compaction.
- **Signed net exposure (`i64` checked arithmetic):** Tracks per-`(account_id, instrument_id)` signed exposure and verifies `|exposure + signed_delta| <= max_net_exposure_minor` via `checked_add` and `unsigned_abs()` (safe even at `i64.MIN`), permitting risk-reducing opposite-side trades/refunds while blocking exposure-increasing breaches.
- **Zero state pollution on declines & dry runs:** `evaluate` never mutates state, and declined `evaluate_and_record` calls never advance `last_timestamp`, evict velocity windows, or alter net exposure.

## Install

```sh
blood pkg add github:blood-finance/blood-risk@v0.1.0 --name blood_risk
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_risk"
        source: .Git {
            url: "https://github.com/blood-finance/blood-risk"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_risk
```

## Quick Example

```blood
namespace demo

pub fn run_demo() -> blood_risk.RiskDecision fails { blood_risk.Error } {
    let policy: blood_risk.RiskPolicy = blood_risk.RiskPolicy {
        min_amount_minor: 100,
        max_amount_minor: 10_000,
        max_net_exposure_minor: 25_000,
        windows: [
            blood_risk.VelocityWindow { window_secs: 60, max_count: 3, max_volume_minor: 15_000 },
            blood_risk.VelocityWindow { window_secs: 3600, max_count: 20, max_volume_minor: 100_000 },
        ],
        blocked_accounts: [999],
        blocked_countries: ["KP", "IR"],
        allowed_currencies: ["USD", "EUR"],
    }
    let engine: blood_risk.RiskEngine = blood_risk.RiskEngine.new(policy)?

    let req: blood_risk.RiskCheckRequest = blood_risk.RiskCheckRequest {
        account_id: 42,
        instrument_id: 1,
        amount_minor: 2_500,
        signed_delta: 2_500i64,
        currency: "USD",
        country: "US",
        timestamp_unix: 1_700_000_000,
    }
    engine.evaluate_and_record(req)
}
```

> Star `blood-risk` to keep fail-closed sanctions checks, multi-window velocity limits, and signed net-exposure controls handy.

## Verification & Benchmarks

Verified on Apple M4 Max (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`, Apple M4 Max) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_risk.bench_evaluate_100_checks` | **4,381.1 ns/iter** | 4,431.7 ns | 1.8 MiB | Fresh engine + 100 mixed multi-window velocity, net exposure, and blocklist checks (90 approved, 10 declined; ~22.8M checks/sec) |
| `blood_risk.bench_velocity_eviction_100` | **2,994.1 ns/iter** | 3,028.8 ns | 1.8 MiB | Fresh engine + 100 single-account checks with continuous 60s sliding-window eviction & compaction (~33.4M ops/sec) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
