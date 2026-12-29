# Security Policy (`blood-risk`)

> **Pre-Alpha / Unaudited:** `blood-risk` is experimental and has not undergone an independent security audit.

## Security Scope

High-priority issues for `blood-risk` include:
- Any bypass of fail-closed evaluation (e.g. short-circuiting past `BlockedAccount`, `BlockedCountry`, `CurrencyNotAllowed`, amount bounds, velocity caps, or net exposure limits)
- Declined requests or dry-run `evaluate` calls mutating `last_timestamp`, evicting velocity windows, or altering signed net exposure
- Integer overflow/underflow traps in sliding-window expiry (`ts + window_secs <= now`), velocity accumulation, or signed `i64` net exposure tracking
- Non-deterministic reason ordering or replay divergence across identical input streams
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
