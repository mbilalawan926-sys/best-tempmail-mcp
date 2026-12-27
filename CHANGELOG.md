# Changelog

## 1.1.0 (28 Dec 2026)

- **A short `429` during a wait no longer fails it.** When several tests or jobs wait on one key at once, the API can answer "too many concurrent wait requests" with a `Retry-After` of a few seconds. The wait now pauses for that long (5 seconds if none is given) and keeps waiting within its timeout. A `Retry-After` over 30 seconds is a real limit, such as the free tier's daily cap, and still fails at once.
- Built on the Node SDK 2.0.0: `wait_for_email` now returns mail that had already arrived, and takes optional `since`, `from` and `subject`.

