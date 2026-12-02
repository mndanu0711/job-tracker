# Job Application Tracker

A simple web app built with React, TypeScript, and Vite to keep track of job applications in one place. Your data is saved automatically in your browser.

## What You Can Do

- **Add a job:** Enter the role, company, location, work mode (`Remote`, `Hybrid`, `On-site`), date applied, stage, and optional notes.
- **Change stage:** Update any application's stage between **Saved**, **Applied**, **Interview**, **Offer**, and **Rejected**.
- **Search and filter:** Search by company or role, or filter by stage and work mode.
- **See progress at a glance:** View application counts and summary stats at the top of the page.
- **Delete entries:** Remove applications you no longer want to track.
- **Automatic saving:** Changes are stored in your browser's `localStorage`, with sample jobs loaded on your first visit.

## Built With

- **React 19**
- **TypeScript**
- **Vite**
- **ESLint**

## Folder Overview

```text
src/
├── App.tsx                    # Main app layout, state, filtering, and job list
├── main.tsx                   # App entry point
├── storage.ts                 # Saves and loads jobs from localStorage
├── types.ts                   # TypeScript types for jobs and filters
├── components/
│   ├── ApplicationForm.tsx    # Form for adding a new job application
│   └── summaryBar.tsx         # Displays summary counts and stats
├── data/
│   └── seedData.ts            # Initial sample job applications
└── utils/
    └── calculations.ts        # Filtering and summary calculation logic
