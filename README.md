# Training Management System (TMS) - Web Client

A modern Single Page Application (SPA) built with Angular delivering dedicated, role-based academic portals for Students, Instructors, Registrars, and Administrators.

## Architecture & Tech Stack

- **Framework**: Angular (Standalone Components, Signals, Zoneless Change Detection)
- **State Management**: `@ngrx/signals` Signal Stores (`course.store.ts`, `enrollment.store.ts`) and reactive Angular Signals
- **UI Components & Styling**: Angular Material (`@angular/material`, `@angular/cdk`) and custom modular SCSS (`src/styles.scss`)
- **Real-Time LiveSync**: `@microsoft/signalr` client integration connecting to `/hubs/tms` for live gradebook and enrollment updates
- **Routing & Security**: Functional `roleGuard` guards protecting role-specific portals; HTTP interceptors for automatic JWT Bearer token attachment and error handling
- **Testing**:
  - **Unit Tests**: Vitest with `jsdom` (`npm test`)
  - **E2E Tests**: Playwright (`npm run e2e`)

## Portals & Core Modules

- **Student Portal (`/dashboard`, `/me`)**:
  - Course discovery, prerequisite validation, and enrollment requests.
  - Academic summary: Cumulative GPA calculation, credit progress, and course-by-course letter grades.
  - Verifiable certificate downloads for certified course completions.
- **Instructor Portal (`/instructor-dashboard`, `/instructor/grading`)**:
  - Course gradebook matrix with progressive score submission (Continuous Assessment 20%, Midterm 30%, Final 50%).
  - Real-time student grade calculation, score ceiling validation, and grade approval workflow.
- **Registrar Portal (`/admin/registrar-analytics`, `/enrollments`)**:
  - Student enrollment queue with seat capacity tracking and approval/rejection actions.
  - Course registration statistics and academic analytics.
- **Admin Portal (`/admin-dashboard`, `/admin/courses`, `/admin/users`, `/admin/certificates`)**:
  - Comprehensive course catalog management (capacity, credits, course codes).
  - User role provisioning (Student, Instructor, Admin) and academic certificate auditing.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v20+ recommended)
- [Angular CLI](https://angular.dev/) (`npm install -g @angular/cli`)

### Setup & Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/abuki16/Tms-client.git
   cd Tms-client
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure API Endpoint**:
   Verify backend URL in `src/environments/environment.ts`:
   ```typescript
   export const environment = {
     production: false,
     apiUrl: 'http://localhost:5000/api'
   };
   ```

4. **Start the development server**:
   ```bash
   npm start
   ```
   Navigate to `http://localhost:4200/`. The app will automatically reload when source files change.

## Testing & Quality

- **Unit tests**:
  ```bash
  npm test
  ```
- **End-to-end tests**:
  ```bash
  npm run e2e
  ```
- **Production build**:
  ```bash
  npm run build
  ```

## License

This project is licensed under the MIT License.
