<div align="center">

  <img src="public/logo/logo.png" alt="CareLink Guardian Portal logo" width="150" />

  # CareLink Guardian Portal

  **Healthcare Operations & Family Care Management Platform**

  A role-based web portal for coordinating residential eldercare operations, caregiver activities, and family updates.

  [Live Demo](https://carelink-guardian-portal-one.vercel.app/)

</div>

---

## Overview

CareLink Guardian Portal is a client-side Progressive Web Application (PWA) designed to support day-to-day coordination in residential eldercare facilities. It brings administrators, caregivers, and residents’ family members together through dedicated workspaces and role-specific interfaces.

The application provides tools for resident records, caregiver task tracking, vital-sign entry, handover notes, and family-facing care summaries. Its frontend is designed to remain usable during network interruptions through browser-side persistence and an offline event-queuing approach.

> **Implementation note:** The current application uses pre-populated data and a simulated API integration layer. Live backend connectivity and production clinical workflows are not represented as completed functionality.

## Project Details

| Field | Details |
|---|---|
| Project | CareLink Guardian Portal |
| Developer | **Kurinji Eswar J A** |
| Version | 1.1.0 |
| Application Type | Progressive Web Application |
| Primary Focus | Healthcare operations and family care coordination |
| Live Demo | [carelink-guardian-portal-one.vercel.app](https://carelink-guardian-portal-one.vercel.app/) |

## Features

### Administrator Workspace
- Manage resident profiles and records.
- Assign caregivers and associate family guardians.
- Review operational activity and audit information.
- Configure selected application and simulation settings.

### Caregiver Workspace
- Track daily medication, nutrition, hygiene, and mobility tasks.
- Record vital signs, including blood pressure, blood sugar, SpO₂, pulse, and temperature.
- View input warnings for configured abnormal ranges.
- Maintain shift handover notes and observations.

### Guardian Workspace
- View resident care summaries and task completion information.
- Review available vital-sign charts.
- Follow a read-only activity timeline of caregiver task updates.

### Platform Capabilities
- Role-specific workspaces and protected routes.
- Browser-side state persistence using LocalStorage and IndexedDB.
- Offline event queuing through `careLinkSyncEvents`.
- Service worker-based application asset caching.
- Responsive layouts for desktop, tablet, and mobile screens.

## Technology Stack

| Technology | Version / Standard | Purpose |
|---|---|---|
| Next.js | 15 | Application framework and routing |
| React | 19 | Component-based user interface |
| Tailwind CSS | v4 | Styling and responsive layouts |
| Framer Motion | v11 | UI transitions and animations |
| Chart.js | v4 | Vital-sign and care analytics visualizations |
| IndexedDB | Database schema v4 | Structured browser-side data storage |
| LocalStorage | Web API | Session and lightweight state persistence |
| Service Worker | Web API | Application asset caching and offline support |
| Progressive Web App | PWA standards | Installable web application experience |

## Architecture

The frontend is organized around a central dashboard context that coordinates application state, browser storage, API-client operations, and workspace views.

```text
                         Browser
                            |
                            v
                PWA Service Worker / Cache
                            |
                            v
                  Next.js App Router
                            |
                            v
                 Protected Route Layer
                            |
                            v
               Dashboard Context Provider
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
   Browser Storage     API Client       Presentation UI
   - LocalStorage      - Mock API       - Admin workspace
   - IndexedDB         - Seed data      - Caregiver workspace
   - Event outbox      - Sync events    - Guardian workspace
```

### Application Workflow

1. A user selects a workspace and enters the login flow.
2. The application validates the session through its client-side authentication layer.
3. Protected routes direct the user to the appropriate workspace.
4. Dashboard actions update the application state and browser-side data stores.
5. When the application is offline, supported events are queued locally.
6. The synchronization flow can process queued events when connectivity is available and synchronization is triggered.
7. Updated state is reflected in the relevant workspace views.

## Repository Structure

```text
carelink-guardian-portal/
├── public/
│   └── logo/
│       └── logo.png
├── docs/
│   ├── certificates/
│   ├── screenshots/
│   └── *.md
└── src/
    ├── app/
    │   ├── components/
    │   │   └── ui/
    │   ├── utils/
    │   ├── layout.js
    │   └── page.js
    └── services/
        ├── indexedDb.js
        └── careLinkApi.js
```

*The structure above highlights the principal directories and files documented for this project. Your local repository may contain additional files.*

## Getting Started

### Prerequisites

- Node.js 18 or later (Node.js 20+ recommended).
- npm.

### Installation

```bash
# Clone the repository
git clone <YOUR_REPOSITORY_URL>

# Move into the project directory
cd carelink-guardian-portal

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm run start
```

## Documentation

The `docs/` directory contains supporting project documentation, including:

| Document | Description |
|---|---|
| `SRS.md` | Functional requirements, user roles, and system constraints |
| `HLD.md` | High-level system architecture and workflows |
| `LLD.md` | Detailed design and implementation-level specifications |
| `UI_UX_DESIGN.md` | Interface design system and layout guidelines |
| `FRONTEND_ARCHITECTURE.md` | Frontend structure and component organization |
| `COMPONENT_DOCUMENTATION.md` | Reusable UI component details |
| `ROUTING_DOCUMENTATION.md` | Route structure and access control |
| `STATE_MANAGEMENT.md` | Application state and persistence approach |
| `API_INTEGRATION.md` | API-client design and integration approach |
| `DEPLOYMENT_GUIDE.md` | Build and deployment instructions |
| `TESTING_REPORT.md` | Testing notes and verification results |
| `USER_MANUAL.md` | Workspace usage guidance |
| `ARCHITECTURE_REPORT.md` | Architecture decisions and design notes |

Additional documents may be available in the `docs/` directory.

## Screenshots

Application screenshots are maintained in `docs/screenshots/`. The documented views include:

- Landing page and authentication screens
- Administrator dashboard and resident directory
- Caregiver dashboard and task checklist
- Guardian dashboard
- Reports and notifications
- Settings and mobile-responsive layout
- Beta workspace

## Community Validation

The project’s requirements and selected workflows were reviewed in collaboration with **Renaissance Trust, Ammapet, Salem**, as part of a community engagement activity. The repository includes a reserved location for the related completion certificate:

`docs/certificates/community_connect_certificate.png`

## Current Implementation Scope

The current release is primarily a frontend prototype. It includes browser-side state handling, sample resident and caregiver data, and a simulated API client to support demonstration and testing.

The presence of offline storage and synchronization components should not be interpreted as confirmation of a fully deployed backend synchronization service or a production-ready clinical system.

## Roadmap

Potential areas for further development include:

- Integrating a live backend service.
- Replacing client-side session checks with server-managed authentication.
- Adding real-time updates across administrator and caregiver workspaces.
- Exploring device integration for supported vital-sign measurements.
- Implementing push notifications for relevant care updates.

## License

This project is distributed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

## Acknowledgements

- **Renaissance Trust, Ammapet, Salem** — for providing an opportunity to review selected care workflows.
- **Open-source community** — for the tools, libraries, and documentation that support this project.

---

<div align="center">

  **Developed by Kurinji Eswar J A**

  *CareLink Guardian Portal*

</div>
