<div align="center">

<img src="./assets/logo-icon.png" alt="Fareq M3aya Logo" width="110" />

# ⛪ Fareq M3aya — Smart Church Ministry Platform

**Multi-Tenant SaaS Platform for Spiritual Care, Attendance, Visitation, Fellowship & Church Meeting Management**  
*"Your presence is not a coincidence — God deeply cares about you being here."*

**Built & Operated by [Minova Enterprise](https://minovaenterprise.com/)**

[![Live Platform](https://img.shields.io/badge/Platform-fareqm3aya.com-f59e0b?style=for-the-badge)](https://fareqm3aya.com/)
[![Minova Enterprise](https://img.shields.io/badge/Built%20by-Minova%20Enterprise-2563eb?style=for-the-badge)](https://minovaenterprise.com/)
[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Blazor](https://img.shields.io/badge/Blazor-Interactive%20Server-512BD4?style=for-the-badge&logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-EF%20Core-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)

[النسخة العربية (README.md)](./README.md) • [Detailed Arabic Feature Guide](./FEATURES.md)

</div>

> [!NOTE]
> This repository contains **public documentation and UI screenshots only**.  
> The production source code lives in a **private repository** to protect intellectual property and church data security.

---

## Overview

**Fareq M3aya** is a full-featured, Arabic-first (RTL), **multi-tenant church ministry SaaS platform** built with **.NET 8**, **Blazor Interactive Server**, **PostgreSQL**, and **Docker**. It empowers Coptic Orthodox churches, priests, servants, and youth members with a unified digital home covering:

- Daily spiritual growth (**Devotion Stations & Interactive Grace Tree**)
- Smart church operations (**QR Attendance with Offline Sync**, **Visitation Tracking**, **Stages & Members Management**)
- Community engagement (**Real-Time Chat**, **Daily Fellowship Wall**, **Bible Quizzes**, **Trips & Bookings**)
- Gamified encouragement (**Ficky Points Economy & Gift Store**)
- Automated outreach (**Web Push Notifications** + **WhatsApp Baileys Microservice**)

Each church meeting receives its own **subdomain** (e.g. `st-mary.fareqm3aya.com`), isolated data boundary, custom logo, colors, slogan, and personalized PWA manifest.

---

## Screenshots

### Login Portal — Desktop (Light & Dark Mode)
<table>
  <tr>
    <td align="center"><b>Light Mode</b></td>
    <td align="center"><b>Dark Mode</b></td>
  </tr>
  <tr>
    <td><img src="./assets/login-desktop-light.png" alt="Login Desktop Light" width="100%" /></td>
    <td><img src="./assets/login-desktop-dark.png" alt="Login Desktop Dark" width="100%" /></td>
  </tr>
</table>

### Login Portal — Mobile PWA
<table>
  <tr>
    <td align="center"><b>Mobile Light</b></td>
    <td align="center"><b>Mobile Dark</b></td>
  </tr>
  <tr>
    <td><img src="./assets/login-mobile-light.png" alt="Login Mobile Light" width="240" /></td>
    <td><img src="./assets/login-mobile-dark.png" alt="Login Mobile Dark" width="240" /></td>
  </tr>
</table>

### Core Application Screens
<table>
  <tr>
    <td align="center"><b>Home & Daily Verse</b></td>
    <td align="center"><b>Interactive Grace Tree</b></td>
    <td align="center"><b>Daily Devotion Stations</b></td>
    <td align="center"><b>Fellowship Wall</b></td>
  </tr>
  <tr>
    <td><img src="./assets/dashboard-home.png" alt="Dashboard Home" width="190" /></td>
    <td><img src="./assets/grace-tree.png" alt="Grace Tree" width="190" /></td>
    <td><img src="./assets/devotion-stations.png" alt="Devotion Stations" width="190" /></td>
    <td><img src="./assets/fellowship-wall.png" alt="Fellowship Wall" width="190" /></td>
  </tr>
</table>

---

## Core Modules (15 Modules)

1. **Multi-Tenancy & Subdomain Isolation** — Hierarchy of Eparchies → Churches → Meeting Tenants with custom branding, colors, logos, slogans, and dynamic per-tenant PWA manifests.
2. **Daily Spiritual Devotion & Grace Tree** — Three interactive daily stations (Hymn, Prayer Pause, Daily Gospel Reading) that grow a visual Grace Tree and track streaks and badges.
3. **Personalized Daily Scripture & Share Cards** — Role-aware daily verses rendered into downloadable/shareable WhatsApp image cards.
4. **Smart QR Attendance & Offline Sync** — Personal member QR codes, built-in camera scanner (`html5-qrcode`), manual entry, early-arrival bonuses, absence radar, and local offline queue that auto-syncs once connectivity returns.
5. **Daily Fellowship Wall («تأمل فارق في يومي»)** — Text, voice notes, images, videos, and YouTube embeds; automatic midnight Cairo rollover into an archive tab; protected official SuperAdmin broadcasts; instant real-time reaction sync; chunked HTTP video upload with live progress and FFmpeg `H.264 +faststart` transcoding; client-side WebP image compression.
6. **Real-Time Community Chat** — 9 room types (General, Stage-Restricted, Prayer & Reflection, Bible Study & Quizzes, Fun & Games, Official Announcements read-only, Servants Only, Custom Groups, and 1-on-1 Direct Messages) with replies, pins, polls, voice notes, images, documents/PDF preview, media gallery, emoji reactions, quiet hours, and per-second read receipts.
7. **Pastoral Visitation & Care Status** — 7 visitation types (Phone Call, Home Visit, Church Meeting, WhatsApp Chat, Prayer Together, Street/Cafe, Other) and 5 care statuses (Active, Irregular, Dormant, Needs Urgent Care, Newcomer) with birthday greeting cards.
8. **Confidential Confession & Counseling Notes** — Strictly restricted module accessible exclusively to the meeting's Priest.
9. **Ficky Spiritual Economy & Gift Store** — Configurable point rewards for attendance, early arrival, devotion stations, full devotion streaks, quizzes, fellowship posts, memory verses, and acts of service, redeemable for real gifts with order tracking.
10. **Announcements, Trips & Bookings** — Manage Trips, Spiritual Days, Parties, Weekly Meetings, and General notices; seat booking with InstaPay, Vodafone Cash, Cash, or Other payment methods; receipt upload and admin review workflow.
11. **Bible Quizzes & Competitions** — Timed competitions with auto-grading, leaderboard rankings, and automatic Ficky point payouts.
12. **Web Push Notifications (VAPID)** — Background notifications that reach users even when the app/browser is closed (daily verse at midnight, reflections, quizzes, trips/events, and chat messages) with deep-link navigation (`client.navigate`).
13. **WhatsApp Automation Microservice** — Dedicated Node.js/Baileys service powering OTP codes, password resets, welcome messages, birthday greetings, absence care, Friday reminders, neglected-member outreach, devotion encouragement, streak recovery, booking confirmations, and quiz/trip broadcasts.
14. **Super Admin Central Portal & Audit Logs** — Global dashboard, tenant lifecycle management, impersonation mode, global broadcasts, and searchable audit logs.
15. **Automated Backups, Excel Exports & Mobile Apps** — Weekly automatic Saturday JSON backups + manual backups, Excel exports via `ClosedXML`, installable PWA, and Capacitor projects for Android & iOS.

---

## Role-Based Access Control (7 Roles)

| Role | Scope & Permissions |
| --- | --- |
| **Super Admin** | Platform-wide management of eparchies, churches, tenants, global broadcasts, backups, and audit logs |
| **Priest** | Full spiritual oversight of the meeting, confidential counseling notes, servants and members |
| **General Servant** | Meeting configuration, stages, members, announcements, quizzes, Ficky store, and WhatsApp settings |
| **Servant Leader** | Stage-level attendance, visitation, and member/servant oversight |
| **Servant** | Attendance check-in, visitation logging, community chat, and fellowship wall |
| **Trip Coordinator** | Managing trips/events, manual booking entry, and payment receipt verification |
| **Member** | Daily devotion & Grace Tree, Ficky wallet & store, quizzes, trip bookings, chat, and fellowship wall |

---

## Architecture & Tech Stack

```mermaid
flowchart LR
    U["Web / PWA / Android / iOS"] --> CF["Cloudflare CDN & SSL"]
    CF --> NPM["Nginx Proxy Manager"]
    NPM --> WEB["FareqM3aya.Web (Blazor Server / .NET 8)"]
    WEB --> APP["FareqM3aya.Application"]
    APP --> DOM["FareqM3aya.Domain"]
    WEB --> INF["FareqM3aya.Infrastructure"]
    INF --> DB[("PostgreSQL")]
    INF --> WA["WhatsApp Microservice (Baileys)"]
    INF --> FF["FFmpeg Video & WebP Optimizer"]
    INF --> PUSH["Web Push (VAPID)"]
```

- **Backend & Architecture:** Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Web`), C# 12, .NET 8, EF Core
- **UI & Client:** Blazor Interactive Server, TailwindCSS, FontAwesome 6, RTL Arabic, Light/Dark themes
- **Real-Time & Caching:** SignalR, In-Memory Sync Bus, Brotli/Gzip response compression, `HTTP 206` unbuffered media streaming, unified Cloudflare CDN caching
- **Security:** `BCrypt` password hashing, persistent `DataProtection` keyring, strict tenant isolation, CSP/HSTS/X-Frame-Options/Permissions-Policy headers, built-in API & upload rate limiters
- **Packaging:** Docker & Docker Compose, Installable PWA (Service Worker), Capacitor (Android & iOS)

---

## License & Ownership

Developed and operated by **[Minova Enterprise](https://minovaenterprise.com/)**.  
All rights reserved © 2026.
