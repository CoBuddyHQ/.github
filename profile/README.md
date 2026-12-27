<div align="center">

# KoBuddy HQ

### Building trusted social experiences through technology, safety, and human connection.

**A connected platform for customers, companions, and operations — designed with trust, safety, and real-time experiences in mind.**

<p>
  <a href="https://github.com/CoBuddyHQ/CobuddyCustomerIntegration"><img alt="KoBuddy Customer App" src="https://img.shields.io/badge/KoBuddy_Customer-React_Native-14B8A6?style=for-the-badge&logo=react&logoColor=white" /></a>
  <a href="https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration"><img alt="KoBuddy Companion App" src="https://img.shields.io/badge/KoBuddy_Companion-React_Native-2563EB?style=for-the-badge&logo=react&logoColor=white" /></a>
  <a href="https://github.com/CoBuddyHQ/CoBuddy-Admin"><img alt="KoBuddy Admin Platform" src="https://img.shields.io/badge/KoBuddy_Admin-Web-0F172A?style=for-the-badge&logo=typescript&logoColor=white" /></a>
</p>

<p>
  <img alt="Development status" src="https://img.shields.io/badge/Status-Active_Development-F59E0B?style=flat-square" />
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android_%7C_Web-475569?style=flat-square" />
  <img alt="Backend" src="https://img.shields.io/badge/Backend-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
  <img alt="Language" src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
</p>

[**Explore the Apps**](#-our-products) · [**Android Beta Releases**](#-android-beta-releases) · [**Technology**](#-technology) · [**Mission**](#-our-mission)

</div>

---

## ✨ About KoBuddy

**KoBuddy** (formerly CoBuddy, hosted under GitHub org `CoBuddyHQ`) is a multi-application platform for customer discovery, companion onboarding, KYC verification, bookings, live sessions, and operational oversight. Our engineering focus includes live-camera identity checks, verified bookings, reliable real-time communication, and consistent design across mobile apps and admin tools.

> **Our direction:** Make human connection more accessible while putting trust and safety at the center of the experience.

## 📱 Our Products

| Product | App Icon | What it does | Repository |
|:--|:--|:--|:--|
| **KoBuddy Customer App** | Gold **KB** on navy | Customer-facing Android app for discovery, profiles, live-camera KYC, booking flows, payments, chat, and support. | [View source](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration) |
| **KoBuddy Companion App** | Navy **KB** on gold | Companion-facing Android app for MSG91 login, onboarding, dual KYC (`DigiLocker \| Upload Photo`), requests, live sessions, safety, and earnings. | [View source](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration) |
| **KoBuddy Admin Platform** | — | Web-based operational dashboard for manual KYC verification review, sessions, safety, reconciliation, and management. | [View source](https://github.com/CoBuddyHQ/CoBuddy-Admin) |
| **KoBuddy Backend Services** | — | NestJS REST & Socket.IO APIs deployed on Azure App Service with PostgreSQL & Redis. | [Customer backend](https://github.com/CoBuddyHQ/CobuddyCustomerBackend) · [Companion backend](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend) |

### 📦 Android Beta Releases

For a 64-bit ARM phone, choose **arm64-v8a**. Choose **x86_64** for an x86_64 emulator. Use **Universal** for 32-bit devices or if you are unsure. Install one APK per app.

| App and release | ARM64 phone | x86_64 emulator | Universal |
|:--|:--|:--|:--|
| **Customer** [v1.0.87](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.87) | [Download 61.33 MB](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer_v1.0.87-arm64-v8a.apk) · [SHA-256](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer_v1.0.87-arm64-v8a.apk.sha256) | [Download 67.03 MB](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer_v1.0.87-x86_64.apk) · [SHA-256](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer_v1.0.87-x86_64.apk.sha256) | [Download 174.91 MB](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer-v1.0.87.apk) · [SHA-256](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.87/CoBuddy-Customer-v1.0.87.apk.sha256) |
| **Companion** [v1.0.149](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.149) | [Download 62.30 MB](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion_v1.0.149-arm64-v8a.apk) · [SHA-256](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion_v1.0.149-arm64-v8a.apk.sha256) | [Download 67.84 MB](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion_v1.0.149-x86_64.apk) · [SHA-256](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion_v1.0.149-x86_64.apk.sha256) | [Download 177.67 MB](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion-v1.0.149.apk) · [SHA-256](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.149/CoBuddy-Companion-v1.0.149.apk.sha256) |

Each download has a matching SHA-256 checksum. The in-app updater selects the matching architecture starting with these releases. Earlier versions offer the universal APK.

Companion applications open **Profile Under Review** after successful submission. Use **Check Review Status** to refresh the decision.

**QA status (Dec 27, 2026):** All 12 flow-audit findings (`#01`–`#12`) + **Google Maps Platform unification** (`react-native-maps` `PROVIDER_GOOGLE` on mobile, unified `GoogleMapCanvas` on Admin, Places API (New) `sessionToken`/`placeDetails`, Routes v2 + `computeRouteMatrix` with honest Haversine fallback, Redis `incrWithTtl` quota, zero OSM/Leaflet/Carto runtime code) shipped and verified: Customer [`e42ef05`](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/actions/runs/52068297331) (`58/58` suites, `214/214` tests) · Companion [`c37d3c6`](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/actions/runs/52068365142) (`51/51` suites, `259/259` tests). Live payments/payouts, live Google Maps billing, and Cashfree Azure egress remain **OFF / pending**; physical 2-phone & Vivo Y56 Camera2 E2E remain **PENDING**.

**Backend deployments (3/3 Azure HTTP 200):** [Customer `141e30c`](https://github.com/CoBuddyHQ/CobuddyCustomerBackend/actions/runs/52067768755) (`53/53` suites, `347/347` tests), [Companion `9a6880e`](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend/actions/runs/52067768734) (`61/61` suites, `315/315` tests), and [Admin `af87cd0`](https://github.com/CoBuddyHQ/CoBuddy-Admin/actions/runs/52068474842) / `2ec4c0f` (`45/45` BE suites, `528/528` tests, `39/39` FE contracts).

> [!IMPORTANT]
> To update an existing beta, install the newer APK for the same app. Customer (`com.cobuddycustomer`) and Companion (`com.cobuddycompanion`) keep their respective package IDs and signing keys.
>
> These are **pre-release testing builds**. Android may ask permission to install APKs from outside an app store. Only install builds from official `CoBuddyHQ` repositories.

---

## 🧩 Platform at a Glance

```mermaid
flowchart TB
    C[KoBuddy Customer App] --> CB[Customer Backend]
    P[KoBuddy Companion App] --> PB[Companion Backend]
    A[KoBuddy Admin Platform] --> AB[Admin Services]
    CB --> DB[(PostgreSQL)]
    PB --> DB
    AB --> DB
    CB -. real-time features .-> RT[(Redis / Socket.IO)]
    PB -. real-time features .-> RT
```

*High-level conceptual architecture; implementation details and integrations may vary by service and environment.*

### Key development areas

- **Identity & onboarding** — MSG91 OTP widget login, dual KYC (`DigiLocker | Upload Photo`), live-camera-only selfie capture, and Admin manual review gate before booking.
- **Discovery & bookings** — profiles, availability, booking requests, short unique booking IDs, fee breakdowns, and session authorization.
- **Real-time communication** — messaging, media uploads (PostgreSQL `BYTEA` / optional Cloudinary), session events, and consented active-session location sharing.
- **Payments & operations** — Razorpay integration, earnings, wallet flows, reconciliation, and admin tooling.
- **Trust & safety** — reporting, support, SOS workflows, and access controls.

*Features are active development areas and may be restricted or gated in beta builds.*

## 🛠 Technology

Our projects use technologies across the mobile, web, backend, and infrastructure stack.

| Layer | Technologies |
|:--|:--|
| **Mobile** | React Native, TypeScript |
| **Web** | Next.js, React, TypeScript |
| **Backend** | Node.js, NestJS, REST APIs, Socket.IO |
| **Data** | PostgreSQL (`BYTEA` media storage), Prisma ORM, Redis |
| **Infrastructure** | Docker, GitHub Actions, Azure App Service |
| **Integrations** | MSG91 OTP Widget, Cashfree Secure ID (DigiLocker & Bank Account Sync V2), Razorpay, Cloudinary (optional) |

<p>
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" />
</p>

---

## 🎯 Our Mission

**To create the safest and most trusted companionship platform in India.**

This is our ambition and guiding direction. We work toward it by prioritizing security reviews, clear user flows, reliable services, and thoughtful safeguards throughout development.

## 💠 Core Values

| Principle | What it means to us |
|:--|:--|
| **Trust First** | Build transparent interactions and dependable platform behavior. |
| **Safety by Design** | Consider security, privacy, and user safety from the start. |
| **Verified Experiences** | Require identity verification and manual review with proper controls. |
| **Human Connection** | Use technology to enable meaningful real-world experiences. |

## 🚀 Engineering & Release Workflow

```text
Plan → Develop → Review → Test → Build → Beta Release → Feedback → Improve
```

GitHub Actions builds and publishes signed Android beta APKs on `main`, and [`GitHubUpdatePrompt`](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/blob/main/src/components/system/GitHubUpdatePrompt.tsx) notifies testers in-app when a newer pre-release APK is available (with user-confirmed installation).

## 🤝 Contributing & Security

- For project-specific setup, development, or issue reporting, open the relevant repository above.
- For a proposed change, create an issue or pull request in the relevant public repository.
- **Do not post credentials, personal data, or security vulnerabilities in public issues.** Use a repository's private security-reporting channel when available.

---

<div align="center">

### KoBuddy HQ

**Trust First · Safety by Design · Verified Experiences · Human Connection**

[Explore our GitHub organization](https://github.com/CoBuddyHQ) · [Customer App](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration) · [Companion App](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration)

<sub>Hosted under CoBuddyHQ · Built with a focus on responsible engineering and continuous improvement.</sub>

</div>

---

<!-- google-maps-local-note -->

_Released Dec 25, 2026 in Customer [`v1.0.67`](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.67) / Companion [`v1.0.127`](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.127), Admin `2cb28b1` (`51758894854`), Customer BE `25ccdde`, and Companion BE `2b13a2b`._

### Authoritative Session Extension Lifecycle & Cross-App Timer Sync

- **Root Cause Fixed (Released Dec 25, 2026)**: Removed direct unverified `extendSession` bypasses and immediate local timer increments on both mobile apps. Fixed Customer `sessionClock.ts` double-counting `extensionMinutes` when `endsAt` is present.
- **Approval + Payment-Gated Flow**: Customer requests quote (`POST /sessions/:id/extensions/quote`) → creates `PENDING` extension (`POST /sessions/:id/extensions`, timer unchanged) → Companion receives real-time `session:extension_requested` modal/notification with **Accept / Decline** + expiry countdown → Customer pays via verified **Razorpay Checkout** (`EXT:<extId>`) or isolated **CoBuddy Credits** bucket → Only upon verified settlement does one authoritative server `endsAt` timestamp update and broadcast (`session:updated` + `serverTime`) to Customer, Companion, and Admin (`EXTENDED` with updated `endTime`, `durationMins`, and amounts).
- **Clock-Skew Sync & Recovery**: Both apps compute remaining time from `endsAt` + `serverTime` offset, recover open requests on `AppState` resume/reconnect/polling, and auto-expire open requests when a session ends or cancels.

### Global 3-Mode Theme & Companion Identity Status

- **Appearance (Light / Dark / System Default)**: Both Customer and Companion apps now persist a 3-mode theme preference (`light`, `dark`, `system`) across restarts and account sessions, reacting immediately to OS theme changes via `Appearance.addChangeListener`. Replaced hardcoded dark-only colors in `GitHubUpdatePrompt`, `LiveBookingMapCard` (plus dark/light CartoDB tiles), and Companion `ActiveSessionScreen`. Added optional `CoBuddySystemUi` Android system-bar sync (takes effect on rebuilt APKs).
- **Companion Identity & KYC Status Screen**: `Profile > More > Identity Verification (KYC)` now opens a read-only `IdentityVerificationStatusScreen` backed by `kycSummary` in `GET /companion/kyc/status` — showing separate statuses for Aadhaar/Govt ID, Selfie/Liveness, PAN, Bank payout, and UPI payout, masked details only, sandbox/demo badge, rejection reason + resubmit, remaining steps, and retry on network errors (never auto-restarts KYC when verified).
