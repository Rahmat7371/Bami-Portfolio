# Bami - Dental Clinic Management System

Bami is a full-stack dental clinic management project built with a Flutter frontend and a Node.js/Express backend. The app is designed to help clinics manage patients, appointments, prescriptions, invoices, lab work, expenses, doctor salaries, and user permissions from one system.

> This is a public portfolio page. The private source repository is available on request.

## Project Highlights

- Patient profiles, medical history, tags, and dental charting
- Appointment scheduling with pre-op notes, post-op notes, images, and cancellation tracking
- Prescriptions, QR/PDF generation, and printable clinical documents
- Invoices, payments, procedures, expenses, lab work, and doctor salary tracking
- Dashboard and statistics views for clinic activity
- Role-based access control for owners, admins, doctors, and staff
- Backend API with PostgreSQL, TypeORM migrations, JWT authentication, and Swagger docs
- Flutter UI with multilingual resources and desktop/mobile support

## Tech Stack

**Frontend**

- Flutter
- Dart
- Fluent UI
- BLoC
- Hive
- HTTP
- PDF/printing and QR packages

**Backend**

- Node.js
- Express
- TypeScript
- PostgreSQL
- TypeORM
- JWT authentication
- Swagger API documentation

## Architecture

```text
Bami
+-- frontend/   Flutter application
+-- backend/    Express + TypeScript REST API
```

The frontend handles clinic workflows and user interaction. The backend provides API endpoints for authentication, clinic data, patients, appointments, invoices, prescriptions, permissions, statistics, and file-related operations.

## My Role

I customized, integrated, and prepared the application as a full-stack dental clinic management system. My work included cleaning the project structure, connecting frontend and backend documentation, configuring Git/GitHub, updating ownership references, removing unrelated project files, and preparing the project for portfolio presentation.

## Screenshots

Add screenshots in `assets/screenshots/`, then update the links below.

| Dashboard | Patients | Appointments |
| --- | --- | --- |
| ![Dashboard](assets/screenshots/dashboard.png) | ![Patients](assets/screenshots/patients.png) | ![Appointments](assets/screenshots/appointments.png) |

| Invoice / Prescription | Settings |
| --- | --- |
| ![Invoice or Prescription](assets/screenshots/invoice-prescription.png) | ![Settings](assets/screenshots/settings.png) |

## Running The Project

The source code is private. A typical local development setup uses:

```bash
# Backend
cd backend
npm install
copy .env.example .env
npm run migration:run:dev
npm run dev

# Frontend
cd frontend
flutter pub get
flutter run
```

## Source Code

The full source code is kept private to protect the project implementation and configuration. Access can be shared with selected reviewers on request.

## Status

Portfolio-ready project summary. Screenshots and demo media can be added as the next step.
