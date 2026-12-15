<div align="center">

# CoBuddy HQ

### Building trusted social experiences through technology, safety, and human connection.

**A connected platform for customers, companions, and operations — designed with trust, safety, and real-time experiences in mind.**

<p>
  <a href="https://github.com/CoBuddyHQ/CobuddyCustomerIntegration"><img alt="Customer App" src="https://img.shields.io/badge/Customer_App-React_Native-14B8A6?style=for-the-badge&logo=react&logoColor=white" /></a>
  <a href="https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration"><img alt="Companion App" src="https://img.shields.io/badge/Companion_App-React_Native-2563EB?style=for-the-badge&logo=react&logoColor=white" /></a>
  <a href="https://github.com/CoBuddyHQ/CoBuddy-Admin"><img alt="Admin Platform" src="https://img.shields.io/badge/Admin_Platform-Web-0F172A?style=for-the-badge&logo=typescript&logoColor=white" /></a>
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

## ✨ About CoBuddy

CoBuddy is a multi-application platform being developed to support customer discovery, companion onboarding, bookings, sessions, and operational oversight. Our engineering focus includes secure account flows, verified experiences, reliable real-time communication, and a consistent experience across mobile apps and admin tools.

> **Our direction:** Make human connection more accessible while putting trust and safety at the center of the experience.

## 📱 Our Products

| Product | What it does | Repository |
|:--|:--|:--|
| **CoBuddy Customer App** | Customer-facing Android app for discovery, profiles, booking flows, communication, and support. | [View source](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration) |
| **CoBuddy Companion App** | Companion-facing Android app for onboarding, availability, booking requests, sessions, and earnings workflows. | [View source](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration) |
| **CoBuddy Admin Platform** | Web-based operational interface for platform administration and management. | [View source](https://github.com/CoBuddyHQ/CoBuddy-Admin) |
| **CoBuddy Backend Services** | Service APIs supporting customer, companion, and administrative workflows. | [Customer backend](https://github.com/CoBuddyHQ/CobuddyCustomerBackend) · [Companion backend](https://github.com/CoBuddyHQ/CoBuddyCompanionBackend) |

### 📦 Android Beta Releases

| Android app | Beta release | Direct APK download |
|:--|:--|:--|
| **Customer** | [v1.0.34 release notes](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/tag/v1.0.34) · [All releases](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases) | [CoBuddy-Customer-v1.0.34.apk](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.34/CoBuddy-Customer-v1.0.34.apk) · [SHA-256](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/releases/download/v1.0.34/CoBuddy-Customer-v1.0.34.apk.sha256) |
| **Companion** | [v1.0.77 release notes](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/tag/v1.0.77) · [All releases](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases) | [CoBuddy-Companion-v1.0.77.apk](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.77/CoBuddy-Companion-v1.0.77.apk) · [SHA-256](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration/releases/download/v1.0.77/CoBuddy-Companion-v1.0.77.apk.sha256) |

> [!IMPORTANT]
> These are **pre-release testing builds**, not a claim of production readiness. Android may require permission to install APKs from outside an app store. Only install builds from the official CoBuddyHQ repositories. In-place updates require the same Android application ID and signing key.

---

## 🧩 Platform at a Glance

```mermaid
flowchart TB
    C[Customer Android App] --> CB[Customer Backend]
    P[Companion Android App] --> PB[Companion Backend]
    A[Admin Web Platform] --> AB[Admin Services]
    CB --> DB[(PostgreSQL)]
    PB --> DB
    AB --> DB
    CB -. real-time features .-> RT[(Redis / Socket.IO)]
    PB -. real-time features .-> RT
```

*High-level conceptual architecture; implementation details and integrations may vary by service and environment.*

### Key development areas

- **Identity & onboarding** — account access, profiles, KYC, and verification workflows.
- **Discovery & bookings** — profiles, availability, booking requests, and session management.
- **Real-time communication** — messaging, session events, and location-related features.
- **Payments & operations** — payment integration, earnings, wallet flows, and admin tooling.
- **Trust & safety** — reporting, support, emergency workflows, and access controls.

*Features are development areas and may be incomplete, disabled, or restricted in beta builds.*

## 🛠 Technology

Our projects use or explore technologies across the mobile, web, backend, and infrastructure stack. Not every technology is used by every service.

| Layer | Technologies |
|:--|:--|
| **Mobile** | React Native, TypeScript |
| **Web** | React, TypeScript |
| **Backend** | Node.js, NestJS, REST APIs, Socket.IO |
| **Data** | PostgreSQL, Prisma ORM, Redis, MongoDB |
| **Infrastructure** | Docker, GitHub Actions, Azure, AWS |
| **Integrations** | Razorpay, Cloudinary |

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
| **Verified Experiences** | Develop identity and verification workflows with appropriate controls. |
| **Human Connection** | Use technology to enable meaningful real-world experiences. |

## 🚀 Engineering & Release Workflow

```text
Plan → Develop → Review → Test → Build → Beta Release → Feedback → Improve
```

GitHub Actions builds and publishes signed Android beta APKs on `main`, and [`GitHubUpdatePrompt`](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration/blob/main/src/components/system/GitHubUpdatePrompt.tsx) notifies testers in-app when a newer pre-release APK is available (with user-confirmed installation). Automated beta publishing and device-level flows should still be validated before general public distribution.

## 🤝 Contributing & Security

- For project-specific setup, development, or issue reporting, open the relevant repository above.
- For a proposed change, create an issue or pull request in the relevant public repository.
- **Do not post credentials, personal data, or security vulnerabilities in public issues.** Use a repository's private security-reporting channel when available.

---

<div align="center">

### CoBuddy HQ

**Trust First · Safety by Design · Verified Experiences · Human Connection**

[Explore our GitHub organization](https://github.com/CoBuddyHQ) · [Customer App](https://github.com/CoBuddyHQ/CobuddyCustomerIntegration) · [Companion App](https://github.com/CoBuddyHQ/CoBuddyCompanion-Integration)

<sub>Built with a focus on responsible engineering and continuous improvement.</sub>

</div>
