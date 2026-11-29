# Training Management System (TMS) - Web Client

A modern Single Page Application (SPA) built with Angular delivering dedicated role-based portals for Students, Instructors, Registrars, and Administrators.

## Tech Stack

- **Framework**: Angular (Standalone Components, Signals, Zoneless Change Detection)
- **State Management**: Angular Signals & RxJS
- **UI Components & Styling**: Angular Material & SCSS
- **Real-Time Communication**: @microsoft/signalr
- **HTTP Client**: Angular `provideHttpClient` with functional interceptors (JWT auth & error handling)

## Core Portals

- **Student Portal**: Course browsing, enrollment requests, live grade reports, and certificate downloads.
- **Instructor Portal**: Gradebook matrix with progressive score submission (Continuous, Midterm, Final) and student status tracking.
- **Registrar Portal**: Enrollment review queue, capacity monitoring, and batch approvals.
- **Admin Portal**: User management, course configuration, and academic audit logs.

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

3. **Configure environment**:
   Verify the API URL in `src/environments/environment.ts`:
   ```typescript
   export const environment = {
     production: false,
     apiUrl: 'http://localhost:5000/api'
   };
   ```

4. **Start the development server**:
   ```bash
   ng serve
   ```
   Navigate to `http://localhost:4200/`. The application will automatically reload if you change any source files.

## Build

To build the project for production:

```bash
ng build --configuration production
```

Build artifacts will be stored in the `dist/` directory.

## License

This project is licensed under the MIT License.
