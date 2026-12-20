# CampusPilot AI

CampusPilot AI is an academic management workspace for college students, built with Next.js App Router, React, TypeScript, Tailwind CSS, and browser LocalStorage.

## Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. The public landing page is `/`; the student workspace is `/dashboard`.

## Features

- A centralized fictional student dataset in `src/data/studentData.json`, loaded and shared through React Context.
- Dashboard with live attendance and CIE calculations, shortages, pending/overdue work, upcoming exams and labs, today's saved study sessions, and recommendations.
- CRUD modules for attendance, assignments, laboratory records, internal marks, and examinations.
- A navigable academic calendar for deadlines, derived reminders, and separate AI-generated study/revision sessions.
- A contextual AI planner that sends current academic records and JavaScript-calculated metrics to Gemini through a server-side route.
- Context state persisted in LocalStorage, including generated study plans; stored data is migrated with defaults for newly added fields.

Routes: `/` public landing page, `/dashboard`, `/attendance`, `/assignments`, `/laboratories`, `/marks`, `/exams`, `/calendar`, `/ai-planner`, and `/settings`.

Academic calculations (attendance, classes needed for a target, CIE percentages, overdue work, and exam countdowns) are performed in JavaScript. Gemini provides recommendations and a timetable; its generated sessions never replace assignment, laboratory, or exam dates.

## Gemini configuration

Copy `.env.example` to `.env.local` and set a valid `GEMINI_API_KEY`. The key is read only by `src/app/api/ai/route.ts`; do not commit `.env.local` or expose the value with a `NEXT_PUBLIC_` prefix. `GEMINI_MODEL` can optionally select a supported Gemini model; the server defaults to `gemini-3.5-flash-lite`.

If Gemini is unavailable, unconfigured, or rate-limited, the planner generates and labels a local study plan from the student's academic records instead. To restore Gemini-generated plans, set a valid `GEMINI_API_KEY` (and, on Vercel, redeploy); check the Google AI Studio project quota and allow outbound HTTPS to `generativelanguage.googleapis.com`. Restart the local dev server after changing `.env.local`.

## Validation and deployment

```bash
npm run lint
npm run build
npm start
```

The project is a standard Next.js app and can be imported into Vercel directly. The AI route uses a relative same-origin URL and server environment variables. Academic records are stored in the user's browser; no localhost-only service or external database is required.
