# NexusHub — SaaS Analytics & Workspace Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat&logo=vercel)](https://nexushub-premium-saas-dashboard.vercel.app/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**NexusHub** is a frontend-only SaaS analytics and workspace dashboard concept that brings business insights and day-to-day teamwork together in one place. Explore revenue and user trends, manage projects and tasks, review sample team members and transaction history, and stay on top of notifications—all running locally in the browser with sample data and no backend.

> **Demo Notice:** Everything runs client-side with sample data and simulated authentication. Do not enter real passwords or sensitive customer data.

---

## Table of Contents

- [Live Demo](#live-demo)
- [Screenshots & Preview](#screenshots--preview)
- [Workspace Modules](#workspace-modules)
- [Quick Tour](#quick-tour)
- [Built With](#built-with)
- [Project Structure](#project-structure)
- [Run Locally](#run-locally)
- [Demo Scope & Limitations](#demo-scope--limitations)
- [Deploy on Vercel](#deploy-on-vercel)
- [Developer](#developer)

---

## Live Demo

- **Live Preview:** [https://nexushub-premium-saas-dashboard.vercel.app/](https://nexushub-premium-saas-dashboard.vercel.app/)
- **Demo Access:** Click **Continue with demo account** on the login page to enter immediately, or create a local demo account to preview registration and profile flows.

---

## Screenshots & Preview

|                        Dashboard Overview                        |                       Analytics & Charts                       |
| :--------------------------------------------------------------: | :------------------------------------------------------------: |
| ![Dashboard Overview](public/screenshots/dashboard-overview.jpg) | ![Analytics & Charts](public/screenshots/analytics-charts.jpg) |

|                      Data Table                      |              Login Screen              |
| :--------------------------------------------------: | :------------------------------------: |
| ![Data Table](public/screenshots/data-table.png.jpg) | ![Login](public/screenshots/login.jpg) |

|                        Theme & Settings                        |                                    Mobile View                                     |                                 Auth (Mobile)                                  |
| :------------------------------------------------------------: | :--------------------------------------------------------------------------------: | :----------------------------------------------------------------------------: |
| ![Theme & Settings](public/screenshots/theme-settings.png.jpg) | <img src="public/screenshots/mobile-view.png.jpg" alt="Mobile View" width="220" /> | <img src="public/screenshots/auth-mobile.jpg" alt="Auth Mobile" width="220" /> |

---

## Workspace Modules

| Area              | What it lets you do                                                                                                                                                                     |
| :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard**     | View revenue, total users, active projects, conversion rate, recent activity, and recent transactions at a glance. Switch date ranges, refresh sample insights, or export a report.     |
| **Analytics**     | Explore revenue and user-growth charts, sessions, traffic sources, devices, top countries and pages, and illustrative performance scores. Switch views and export selected data as CSV. |
| **Projects**      | Create, edit, duplicate, and delete projects. Track status, progress, budgets, due dates, and assignees. Search, sort, filter, and switch between card and table views.                 |
| **Tasks**         | Plan work with priorities, assignees, project links, due dates, and statuses. Use board or list views, drag cards across columns on desktop, or update status from the action menu.     |
| **Team**          | Browse local demo members, roles, and statuses; add or edit profiles; track open-task counts. Removing a member clears their task and project assignments in the demo.                  |
| **Transactions**  | Browse sample payment records, sort and filter tables, inspect details, export CSV, and download a clearly labelled demo transaction summary.                                           |
| **Notifications** | Review sample updates from the header or full page; mark read/unread, delete items, or clear the list.                                                                                  |
| **Settings**      | Update local profile and avatar, pick theme and layout, save demo preferences, and export or reset browser-stored workspace data.                                                       |

Use the **command/search palette** (`Ctrl+K` on Windows/Linux or `⌘+K` on macOS) to jump across pages and find projects, tasks, people, and transactions.

---

## Quick Tour

1. Sign in with the **demo account** and pick a date range on the dashboard.
2. Open **Projects** to create a project and assign team members.
3. Add tasks for that project, then drag them across columns or update status from the action menu.
4. Visit **Analytics** to compare charts and download a sample CSV report.
5. Check **Transactions**, **Notifications**, and **Settings** to explore persistence and reset options.

Edits to projects, tasks, team members, notifications, and preferences persist in browser storage when available. Use **Reset demo data** in **Settings** to restore initial sample state.

---

## Built With

| Area                       | Technology                          |
| :------------------------- | :---------------------------------- |
| **Interface**              | React 19, TypeScript 5              |
| **Build Tool**             | Vite 7                              |
| **Styling**                | Tailwind CSS 4                      |
| **Routing**                | React Router 7 (`HashRouter`)       |
| **State & Persistence**    | Zustand 5 (`localStorage`)          |
| **Charts**                 | Recharts 3                          |
| **Forms & Validation**     | React Hook Form 7, Zod 4            |
| **Motion, Icons & Toasts** | Framer Motion, Lucide React, Sonner |

> **Architecture Note:** NexusHub is a Vite + React Router app (not Next.js). The `src/app` folder organizes routing and 404 handling, and hash URLs (such as `/#/dashboard`) work on static hosts without server rewrites.

---

## Project Structure

```text
index.html              Vite entry and initial theme setup
public/favicon.svg      NexusHub favicon
public/screenshots/     Preview screenshots for README
src/
├── app/                Router and 404 page
├── components/         Reusable UI, layout, and charts
├── constants/          Navigation, options, and sample seed data
├── features/           Dashboard, analytics, projects, tasks, team, and other sections
├── hooks/              Theme, analytics, pagination, search, and hydration
├── lib/                Validation, formatting, CSV, and storage helpers
├── services/           Sample data and simulated account logic
├── stores/             Zustand state and browser persistence
├── types/              Shared domain types
└── utils/              Date, color, ID, and class-name helpers
Run Locally
Prerequisites
Node.js ^20.19.0 or >=22.12.0 and npm

Install & Start
Bash
npm ci --include=dev
npm run dev
Vite typically serves on http://localhost:5173. Dev dependencies are required so TypeScript (tsc) is available locally.

Typecheck, Build & Preview
Bash
npm run typecheck
npm run build
npm run preview
npm run build runs type-checking before Vite and outputs to dist/ (preview usually runs on port 4173). Chart bundles may emit a Vite chunk-size warning even on successful builds. Automated lint and browser E2E suites are not configured yet.

Demo Scope & Limitations
Sample Data Only: Analytics, performance scores, and transactions are generated mock data with no real payments or refunds.

Simulated Auth & Guards: Demo passwords are reversibly encoded in browser storage (not hashed), and route guards are client-side only.

Local Storage Scope: Custom demo accounts in the same browser share the local workspace; deleting an account does not wipe workspace data. Storage may be blocked or cleared.

Non-Active Settings: Password reset does not send email; 2FA, devices, and email/push toggles are UI demonstrations. Language, timezone, and currency preferences do not yet localize the full app.

Deploy on Vercel
Push the repository to GitHub.

Import into Vercel with the Vite preset and repository root.

Set build command to npm run build and output directory to dist.

Verify demo login, routing, and mobile responsiveness on the live deployment.

## 👨‍💻 Developer

**Mohamed Khamis** — Front-End Developer

[![GitHub](https://img.shields.io/badge/GitHub-Account-181717?style=flat&logo=github)](https://github.com/mohammedkhames792)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/mohamed-khamis-b50485270/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Website-0F172A?style=flat&logo=google-chrome)](https://my-portfolio-three-lemon-10.vercel.app/)

```
