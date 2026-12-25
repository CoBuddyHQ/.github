# KoBuddy HQ (CoBuddyHQ GitHub Organization Profile)

This repository contains the public GitHub organization profile for **[KoBuddy HQ (`CoBuddyHQ`)](https://github.com/CoBuddyHQ)**.

The organization homepage is rendered from [`profile/README.md`](profile/README.md).

- KoBuddy Customer [v1.0.77](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.77) · [**Download Customer for ARM64**](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.77/CoBuddy-Customer_v1.0.77-arm64-v8a.apk)
- KoBuddy Companion [v1.0.139](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.139) · [**Download Companion for ARM64**](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.139/CoBuddy-Companion_v1.0.139-arm64-v8a.apk)
- [KoBuddy Admin Platform](https://github.com/CoBuddyHQ/CoBuddy-Admin)
- [Customer Backend](https://github.com/CoBuddyHQ/CobuddyCustomerBackend) · [Companion Backend](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend)

For updates to the organization profile, edit `profile/README.md`.

For x86_64, universal APKs and SHA-256 checksums, see the [Android downloads](profile/README.md).

**QA status (Dec 25, 2026):** Customer signed release [51824949416](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/actions/runs/51824949416) (`2254c62`, booking-scoped Active/Past chats, read-only lock banner, unpaid chat/call gate, fake Online Now removed, 16 KB alignment) and Companion signed release [51824936886](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51824936886) (`81cfada`, includes `v1.0.137` early-end warning + `v1.0.138` auto-logout fix + ended-session call button lock, 48h hold copy, dark-mode statement UI, 16 KB alignment) succeeded. Companion [PR #39](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/39) is included in signed release [51780568372](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51780568372); main TypeScript and 249/249 unit tests passed. Test-only [PR #40](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/pull/40) passed 251/251 tests, including the rendered category screen with mocked save/reload and retry. [Fresh API 35 x86_64 emulator smoke](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/51783592729) verified checksum, installation and launch without immediate app crash. Physical ARM64 phone, actual account login/category save/relogin and end-to-end KYC/payment remain unverified.

**Backend deployments:** [Customer bfda777](https://github.com/CoBuddyHQ/CobuddyCustomerBackend/actions/runs/51824961701) (partial/multi-payment refund tracking per order + strict booking-scoped chat/call/edit/typing gates + voluntary cancel full refund), [Companion c59a649](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend/actions/runs/51824947530) (`sid`-preserving token refresh + 503 DB fail-closed + 48h hold + no fake GSTIN/double fee + terminal call cleanup) and [Admin 2cb28b1](https://github.com/CoBuddyHQ/CoBuddy-Admin/actions/runs/51758894854) succeeded.
