# Training Management System (TMS) - Frontend Client

[![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Angular Material](https://img.shields.io/badge/Material-22-blue?logo=angular)](https://material.angular.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-Passing%20(29%20Tests)-6E9F18?logo=vitest&logoColor=white)](https://vitest.dev/)
[![SignalR](https://img.shields.io/badge/SignalR-Real--Time-0078D4?logo=microsoft&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/signalr)

The **`Tms-client`** is the modern Single Page Application (SPA) frontend for the Training Management System (TMS). Developed using **Angular 22** with standalone components, zoneless change detection, and reactive signal stores, it provides intuitive, role-specific portals for Administrators, Instructors, Students, and Registrars.

---

## Table of Contents

- [Core Portals & Features](#core-portals--features)
- [Architecture & Frontend Highlights](#architecture--frontend-highlights)
- [Role-Based Access Control](#role-based-access-control)
- [Project Directory Structure](#project-directory-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation & Local Server](#installation--local-server)
- [Testing & Quality Assurance](#testing--quality-assurance)
- [Environment Configuration](#environment-configuration)

---

## Core Portals & Features

### 1. Student Progress & Learning Dashboard (`/dashboard`, `/me`)
- **Real-Time Status & Enrollment Notices**: Direct notification banners informing students of enrollment request approval status.
- **Credit Milestone Tracking**: Visual progress bar tracking completed academic credits against the 120-credit graduation requirement.
- **Cumulative GPA Engine**: Real-time calculated GPA based on officially certified courses.
- **Credential Center**: Access and download official verified academic certificates issued by institutional administration.

### 2. Instructor Assessment & Grading Portal (`/instructor-grading`, `/instructor-dashboard`)
- **Standardized 100% Curriculum Matrix**: Pre-configured weighting:
  - Continuous Assessment: 20% (Max 20 pts)
  - Midterm Examination: 30% (Max 30 pts)
  - Final Examination: 50% (Max 50 pts)
- **Progressive Mark Entry**: Instructors can record component marks incrementally as exams conclude without waiting for full semester completion.
- **Approval Lockout Guard**: Table inputs and submission buttons are disabled with a visual lock (`🔒 Pending Admin Approval`) if the student's enrollment has not been formally approved by an administrator.
- **Quick Component Assessor**: Direct dropdown-driven score input with real-time score boundary validation.

### 3. Administrator Governance Center (`/admin-dashboard`, `/admin/courses`, `/admin/users`)
- **Enrollment Approval Grid**: Review student enrollment requests with one-click approval or rejection.
- **Course Offering Management**: Create, update seat limits, and assign certified instructors.
- **Certificate Governance**: Issue serialized credentials (`CERT-YYYY-XXXX`) with automated grade range validation ($[0.00, 4.00]$).
- **User Role Management**: Manage institutional accounts and role elevation without direct database access.

### 4. Registrar Analytics Dashboard (`/admin/registrar-analytics`)
- **Honors Cohort Analytics**: Instant metric for active students maintaining a $\ge 3.00$ GPA.
- **Enrollment Rankings**: Comparative distribution graphs showing course enrollment volumes.
- **Outreach Audit**: Automated filtering identifying registered students without active course enrollments.

### 5. Universal Notification System
- **Accessible Toast & Snackbars**: Powered by Angular Material `MatSnackBar`, replacing all browser `alert()` popups with themed feedback (Success, Error, Warning, Info).
- **SignalR Real-Time Sync**: Live connection updating gradebook matrices and enrollment counters dynamically.

---

## Architecture & Frontend Highlights

- **Angular 22 Standalone Architecture**: Built entirely with standalone components, omitting legacy `NgModule` overhead for faster loading and modular design.
- **Zoneless & Signal-Powered Reactivity**: Employs Angular Signals (`signal`, `computed`, `effect`) for fine-grained reactivity.
- **Signal Stores (`@ngrx/signals`)**: Lightweight, decoupled state management (`CourseStore`, `EnrollmentStore`).
- **HTTP Interceptor Pipeline**:
  - `jwtInterceptor`: Attaches Bearer authentication headers to authenticated requests.
  - `credentialsInterceptor`: Handles secure cookie session credentials.
  - `errorInterceptor`: Translates backend RFC 7807 `ProblemDetails` errors into actionable user toasts.
- **Client Route Guards**: Protected by `roleGuard` preventing unauthorized navigation across role boundaries.

---

## Role-Based Access Control

The client enforces role-based routing based on authenticated user claims:

| Route Path | Allowed Roles | Description |
| :--- | :--- | :--- |
| `/login` | Public | Authentication portal |
| `/register` | Public | Student account self-registration |
| `/dashboard` | Student, Instructor, Admin | Course enrollment & catalog browsing |
| `/me` | Student, Instructor, Admin | Personal academic progress & transcripts |
| `/instructor-dashboard` | Instructor, Admin | Instructor course overview |
| `/instructor-grading` | Instructor, Admin | 100% Curriculum gradebook matrix |
| `/admin-dashboard` | Admin | Administrative governance portal |
| `/admin/courses` | Admin | Course catalog administration |
| `/admin/users` | Admin | User account & role administration |
| `/admin/certificates` | Admin | Certificate issuance & revocation |
| `/admin/registrar-analytics` | Registrar, Admin | Institutional academic KPIs & rankings |
| `/unauthorized` | Public | Access denied fallback view |

---

## Project Directory Structure

```text
src/
├── app/
│   ├── admin/                         # Governance forms and controls
│   ├── components/                    # Shared UI components
│   ├── features/                      # Standalone feature modules
│   │   ├── admin-dashboard/
│   │   ├── certificate-management/
│   │   ├── course-detail/
│   │   ├── course-management/
│   │   ├── enrollment-form/
│   │   ├── enrollment-list/
│   │   ├── grade-submission/
│   │   ├── instructor-dashboard/
│   │   ├── instructor-grading/
│   │   ├── login/
│   │   ├── register/
│   │   ├── registrar-dashboard/
│   │   ├── student-dashboard/
│   │   ├── student-progress/
│   │   └── user-management/
│   ├── guards/                        # roleGuard route protection
│   ├── interceptors/                  # JWT, Anti-CSRF, and Error handling
│   ├── models/                        # TypeScript DTOs and entity interfaces
│   ├── services/                      # ToastService, AuthService, LiveSyncService
│   ├── store/                         # @ngrx/signals stores
│   ├── app.config.ts                  # Zoneless change detection & providers
│   └── app.routes.ts                  # Declarative route configuration
└── styles.scss                        # Universal design tokens and toast styles
```

---

## Getting Started

### Prerequisites

Ensure you have installed:
- [Node.js](https://nodejs.org/) (Version 22.x or later recommended)
- [npm](https://www.npmjs.com/) (Version 10.x or later)
- Running instance of the `TmsApi` backend (default `https://localhost:5049`)

---

### Installation & Local Server

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm start
   # or
   ng serve
   ```

3. **Navigate in browser**:
   Open `http://localhost:4200/`.

---

## Testing & Quality Assurance

### Unit Tests (Vitest)
```bash
npm test
```
Executes the comprehensive component and store test suite (21 test files, 29 passing tests).

### End-to-End Tests (Playwright)
```bash
npm run e2e
# or with UI runner:
npm run e2e:ui
```

### Production Build
```bash
npm run build
```
Creates an optimized production build in `dist/tms-client`.

---

## Environment Configuration

Backend endpoint URLs and feature toggles are configured in:
- `src/environments/environment.ts` (Production)
- `src/environments/environment.development.ts` (Local Development)

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://localhost:5049/api',
  hubUrl: 'https://localhost:5049/hubs/live-sync'
};
```
*(No sensitive keys or credentials are stored within client source code).*
