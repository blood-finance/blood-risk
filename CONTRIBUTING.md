# Contributing to `blood-risk`

`blood-risk` is a pure, deterministic, zero-capability (`caps: []`), zero-float pre-trade and payment risk engine written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Explicit time & zero floats:** Every check takes an explicit caller-supplied `timestamp_unix: u64` (monotonic non-decreasing) and exact integer minor units (`u64` / checked `i64`).
- **Fail-closed full evaluation:** Never short-circuit past sanctions, blocklists, allowlists, velocity caps, or net exposure checks — return every triggered `RiskReason` in deterministic canonical order without duplicates.
- **Zero state pollution on declines:** Dry-run `evaluate` and any `Declined` `evaluate_and_record` call must leave `last_timestamp`, sliding-window velocity history, and net exposure untouched.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check`. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
