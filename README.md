# KoBuddy HQ (CoBuddyHQ GitHub Organization Profile)

This repository contains the public GitHub organization profile for **[KoBuddy HQ (`CoBuddyHQ`)](https://github.com/CoBuddyHQ)**.

The organization homepage is rendered from [`profile/README.md`](profile/README.md).

- KoBuddy Customer [v1.0.76](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.76) · [**Download Customer for ARM64**](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.76/CoBuddy-Customer_v1.0.76-arm64-v8a.apk)
- KoBuddy Companion [v1.0.136](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.136) · [**Download Companion for ARM64**](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.136/CoBuddy-Companion_v1.0.136-arm64-v8a.apk)
- [KoBuddy Admin Platform](https://github.com/CoBuddyHQ/CoBuddy-Admin)
- [Customer Backend](https://github.com/CoBuddyHQ/CobuddyCustomerBackend) · [Companion Backend](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend)

For updates to the organization profile, edit `profile/README.md`.

For x86_64, universal APKs and SHA-256 checksums, see the [Android downloads](profile/README.md).

**QA status (Dec 25, 2026):** Customer signed release [51817724716](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/actions/runs/51817724716) (`b7cb1a5`, pre-payment refund policy card, quote expiry countdown, cancellation receipt & retry UI, native Razorpay fixes, 16 KB alignment) and Companion signed release [51806156873](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51806156873) (`3966e68`, DigiLocker deep-link listener + onboarding limits) succeeded. Companion [PR #39](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/39) is included in signed release [51780568372](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51780568372); main TypeScript and 249/249 unit tests passed. Test-only [PR #40](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/40) passed 251/251 tests, including the rendered category screen with mocked save/reload and retry. [Fresh API 35 x86_64 emulator smoke](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51783592729) verified checksum, installation and launch without immediate app crash. Physical ARM64 phone, actual account login/category save/relogin and end-to-end KYC/payment remain unverified.

**Backend deployments:** [Customer 96a86ca](https://github.com/CoBuddyHQ/CobuddyCustomerBackend/actions/runs/51817697795) (`v2.0-sandbox` refund policy, paise math, lookup-first retry worker, webhook amount/mode validation), [Companion 6971d4e](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend/actions/runs/51817707128) (hold unpaid companion earnings on refunded bookings) and [Admin 2cb28b1](https://github.com/CoBuddyHQ/CoBuddy-Admin/actions/runs/51758894854) succeeded.
