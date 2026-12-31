# `blood-risk` — Agent & Contributor Guide

Fail-closed sliding-window velocity, notional exposure, ISO-3166, and kill-switch pre-trade/payment risk engine (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_risk.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `policy.blood` — Risk policy definitions, limits, ISO-3166 allow/deny lists, and kill-switch states
- `engine.blood` — Deterministic sliding-window velocity tracker and pre-trade/payment evaluator
- `risk_tests.blood / bench_tests.blood` — Fail-closed bypass, boundary, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` (timestamps supplied explicitly) and zero floats.
- Fail closed on overflow, invalid country codes, breached limits, or active kill switches (zero false bypasses).
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
