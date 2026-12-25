# KoBuddy HQ (CoBuddyHQ GitHub Organization Profile)

This repository contains the public GitHub organization profile for **[KoBuddy HQ (`CoBuddyHQ`)](https://github.com/CoBuddyHQ)**.

The organization homepage is rendered from [`profile/README.md`](profile/README.md).

- KoBuddy Customer [v1.0.79](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.79) · [**Download Customer for ARM64**](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.79/CoBuddy-Customer_v1.0.79-arm64-v8a.apk)
- KoBuddy Companion [v1.0.141](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.141) · [**Download Companion for ARM64**](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.141/CoBuddy-Companion_v1.0.141-arm64-v8a.apk)
- [KoBuddy Admin Platform](https://github.com/CoBuddyHQ/CoBuddy-Admin)
- [Customer Backend](https://github.com/CoBuddyHQ/CobuddyCustomerBackend) · [Companion Backend](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend)

For updates to the organization profile, edit `profile/README.md`.

For x86_64, universal APKs and SHA-256 checksums, see the [Android downloads](profile/README.md).

**QA status (Dec 26, 2026):** Customer signed release [51830597392](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/actions/runs/51830597392) (`8cb4711`, two-tab Book Now / Schedule Later switcher, 3/5/10 km radius pills, expand & scheduled CTAs, rounded distance privacy note, includes `v1.0.78` booking rules) and Companion signed release [51832648912](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51832648912) (`86a90ff`, independent Schedule Later opt-in toggle + consented foreground live GPS heartbeat, includes `v1.0.140` Book Now / Scheduled rules copy) succeeded. Companion [PR #39](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/39) is included in signed release [51780568372](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51780568372); main TypeScript and 249/249 unit tests passed. Test-only [PR #40](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/40) passed 251/251 tests, including the rendered category screen with mocked save/reload and retry. [Fresh API 35 x86_64 emulator smoke](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51783592729) verified checksum, installation and launch without immediate app crash. Physical ARM64 phone, actual account login/category save/relogin and end-to-end KYC/payment remain unverified.

**Backend deployments:** [Customer c79e6b1](https://github.com/CoBuddyHQ/CobuddyCustomerBackend/actions/runs/51832626131) (live KYC review evidence + private media proxy + BYTEA backup + masked doc persistence + resubmission + customer-side 30m overlap guard), [Companion 6875bab](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend/actions/runs/51832634071) (live review evidence + private media proxy + fresh live GPS distance fallback + `PUT /scheduled` opt-in + offline scheduled discovery + 24h/1h/15m reminder cron + quiet active-session alerts) and [Admin 2cb28b1](https://github.com/CoBuddyHQ/CoBuddy-Admin/actions/runs/51758894854) succeeded.
