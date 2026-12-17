# Daily Checklist 20FIT

A web-based daily cleaning checklist application for gym operations. The application helps staff submit opening and closing cleaning reports, attach photo evidence, and report facility issues. It also provides an HRD dashboard for monitoring submitted reports.

**Live Demo:** https://daily-checklist20fit.vercel.app

## Features

### Staff
- Sign in and sign out.
- Password recovery and verification flow.
- Opening checklist submission.
- Closing checklist submission.
- Required checklist completion and photo evidence before submission.
- Facility issue reporting.

### HRD Dashboard
- Dashboard for monitoring daily checking activities.
- Daily and monthly report views.
- Facility issue monitoring with status filters.
- Notifications interface.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (ES Modules)
- **Backend services:** Supabase
- **Authentication:** Supabase Auth
- **Database:** Supabase (PostgreSQL)
- **File Storage:** Supabase Storage
- **Hosting:** Vercel

## Project Structure

```text
daily-checklist20fit/
├── assets/
│   └── img/
├── css/
│   └── style.css
├── js/
│   ├── auth.js
│   ├── checklist.js
│   ├── forgot-password.js
│   ├── reset-password.js
│   ├── reset-store.js
│   ├── supabase-client.js
│   ├── supabase.js
│   └── verify-code.js
├── closing.html
├── dashboard.html
├── forgot-password.html
├── home.html
├── index.html
├── issue.html
├── opening.html
├── reset-password.html
└── verify-code.html
```

## Getting Started

This project uses Supabase for authentication, database access, and photo storage.

1. Clone the repository:

   ```bash
   git clone https://github.com/mull-17/daily-checklist20fit.git
   cd daily-checklist20fit
   ```

2. Configure your Supabase project and update the connection settings used by the application in the JavaScript files.

3. Configure the required Supabase database tables, authentication settings, Storage bucket, and Row Level Security (RLS) policies to match the application.

4. Serve the project using a local development server (for example, the VS Code Live Server extension). Open `index.html` through that server.

> Do not put Supabase service-role keys, database passwords, or other secret credentials in frontend code. Use appropriate Row Level Security policies to protect application data.

## Application Flow

1. Staff signs in.
2. Staff opens the Opening or Closing checklist.
3. Staff completes all checklist items and uploads photo evidence.
4. The application uploads the photo to Supabase Storage and saves the checklist data to Supabase.
5. HRD monitors checklist submissions and facility issue reports through the dashboard.

## Notes

- Access to the live application may require an authorized account.
- A working Supabase configuration and database setup are required to run the application.
- This repository contains the frontend application; backend services are provided by Supabase.

---

Developed by **Mulyadi**.
