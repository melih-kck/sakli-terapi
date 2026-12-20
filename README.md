# Saklı Terapi

**English** · [Türkçe](README.tr.md) · [Open the demo](https://sakli-terapi.vercel.app/)

[![CI](https://github.com/melih-kck/sakli-terapi/actions/workflows/ci.yml/badge.svg)](https://github.com/melih-kck/sakli-terapi/actions/workflows/ci.yml)

Saklı Terapi explores how people can control what they share during an online counseling session. The prototype lets you switch between client, practitioner and administrator roles to see how each decision changes what others can see.

> [!IMPORTANT]
> This is a technology demo with fictional data. It provides no clinical services and accepts no real registrations, appointments, payments or medical records.

![Saklı Terapi home page](docs/screenshots/landing-overview.jpg)

| Video privacy controls | Administrator review |
| --- | --- |
| ![Session screen with adjustable blur](docs/screenshots/privacy-demo.jpg) | ![Review of a fictional credential](docs/screenshots/admin-review.jpg) |

## Five-minute walkthrough

1. Read the privacy options and demo limitations on the home page.
2. Select **Demoyu Aç** in the Turkish interface. As a client, choose a pseudonym, filter the practitioner directory and book a fictional appointment.
3. Open the session room. Try text, audio and blurred video. Change the blur level, grant permission to show an unblurred image, then revoke it.
4. Switch to the practitioner view. Check the calendar, the client's pseudonym, session controls and reviews.
5. As an administrator, inspect a fictional credential and follow the review decision into the audit log.

[Detailed walkthrough in Turkish](docs/portfolio-demo-guide.md)

## Architecture

```mermaid
flowchart LR
    UI["React 19 + Vite 8"] --> MODE{"App mode"}
    MODE -->|Demo| LOCAL["Fictional data in browser state"]
    MODE -.->|Live feature flags| SB["Supabase"]
    SB --> AUTH["Auth + MFA"]
    SB --> DB["PostgreSQL + row-level security"]
    SB --> STORAGE["Private document storage"]
    UI --> RTC["PeerJS / WebRTC prototype"]
    UI -.-> MON["Sentry monitoring"]
    CI["GitHub Actions"] --> DEPLOY["Vercel"]
```

React Router separates public pages from role-specific views. Demo mode keeps fictional user data out of Supabase and Sentry. The live integration separates public practitioner profiles from identity records and private documents. Administrative operations use MFA and audit logging.

Keep `SUPABASE_SERVICE_ROLE_KEY` on a trusted server. Never put it in a `VITE_` variable. See the [security model](docs/security-model.md).

## Run locally

Use Node.js 24.15.0 or later in the 24.x series to match CI. The project also supports 22.x from 22.22.2 and Node.js 26.0.0 or later.

```bash
git clone https://github.com/melih-kck/sakli-terapi.git
cd sakli-terapi
npm ci
npm run dev
```

The demo runs without Supabase keys. For optional configuration, copy `.env.example` to `.env.local`. The default settings keep live features off.

```env
VITE_APP_MODE=demo
VITE_ENABLE_PUBLIC_REGISTRATION=false
VITE_ENABLE_PROFESSIONAL_APPLICATIONS=false
VITE_ENABLE_LIVE_APPOINTMENTS=false
VITE_ENABLE_LIVE_SESSIONS=false
VITE_ENABLE_PAYMENTS=false
```

## Testing and delivery

```bash
npm audit --audit-level=low
npm audit signatures
npm run lint
npm run check:dead-code
npm test
npm run build
npm run check:performance
npx playwright install chromium firefox webkit
npm run test:e2e
```

| Check | Scope |
| --- | --- |
| Vitest and React Testing Library | 95 unit and component tests |
| Playwright | 7 journeys across 5 profiles, including language persistence, consent, all three roles and document review |
| Browser coverage | Chromium, Firefox, WebKit, Pixel 7 Chromium and iPhone 15 WebKit |
| Page health | 15 public and role-specific routes in desktop and mobile Chromium |
| Accessibility | axe-core WCAG A and AA checks on 15 screens at two viewport sizes, plus 9 keyboard and ARIA checks across 5 profiles |
| Performance | 150 KiB initial transfer budget |

Automated checks cover only part of accessibility. Review keyboard and assistive technology behavior manually as well. Run `npm run screenshots:portfolio` with the development server running to refresh the screenshots.

GitHub Actions runs the checks on pushes to `main`. Dependabot groups React, React DOM and their types separately. The project retains React 19.2.x because the 19.3 upgrade exceeded the initial transfer budget. Security updates remain enabled.

## Project layout

```text
api/             Trusted server endpoints
docs/            Security, operations and release guides
public/          Static demo assets
src/components/  Shared interface components
src/context/     Authentication, profiles, sessions and notifications
src/lib/         Supabase access, security helpers and SQL migrations
src/pages/       Public pages and role-specific screens
e2e/             Cross-browser and accessibility tests
scripts/         Reproducible demo screenshots
```

## Deployment limits

Setting `VITE_APP_MODE=live` alone does not make the prototype ready for real clients. A pilot requires legal review, clinical governance, retention and deletion policies, ownership of credential checks, incident response procedures, a verified communications domain and a closed pilot plan.

Payment endpoints return `503 payments_disabled`. The interface collects no financial data.

Supporting guides in Turkish cover [release readiness](docs/release-readiness.md), [operations](docs/operations-runbook.md), [backup and recovery](docs/backup-recovery.md) and [real-device testing](docs/real-device-acceptance.md).

## Security reports and license

[Report security issues privately](https://github.com/melih-kck/sakli-terapi/security/advisories/new). Avoid posting details in public issues.

The source is available for technical and academic review. The [license](LICENSE) grants no permission to reuse or redistribute it.
