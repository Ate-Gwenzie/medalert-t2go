# MedAlert — Vercel-Ready Campus Medical Response Platform

A responsive, database-free static web application for campus medical assistance, clinic dispatch, responder management, and medical equipment tracking. All data is persisted locally in the browser via `localStorage` and remains fully editable with zero backend or database required.

## Deploy to Vercel

Deploy the project root directly to Vercel (Static site, no build command or output directory override needed):
- **`vercel.json`**: Enables `cleanUrls`, disables trailing slashes, and redirects legacy `*.php` routes to their `*.html` equivalents.
- **No Database / Zero Server Dependencies**: Runs entirely in the browser using `localStorage` (`medalert_app_state_v1`), with automatic initial seed data and a one-click **Reset Demo Data** action in the Clinic Dispatch Console.

## Pages & Structure

- **`index.html`** / **`mainpage.html`**: Student Health Portal (Hero banner, live response status & timeline, 1-Tap SOS beacon, campus emergency hotlines, and live metrics).
- **`form.html`**: Medical request intake form with sample auto-fill, quick symptom/location chips, GPS detection, and urgency triage cards.
- **`sent.html`**: Confirmation screen with live 5-step timeline, tracking details, and inline editing.
- **`history.html`**: Searchable, filterable incident history (`All`, `Active`, `High Urgency`, `Completed`).
- **`admin.html`**: Clinic Dispatch Dashboard (live triage queue, inline status updates, responder dispatch, incident editing & deletion, triage notes, CSV export, print log, and demo reset).
- **`staff.html`**: Staff & Responder Management (roster filters, duty status updates, add/edit/remove responders).
- **`equipment.html`**: Medical Tools & Equipment inventory (stock bars, check out/return, supply restock alerts, add/edit/remove equipment).
- **`login.html`**: Student & Staff Sign-In (`?role=staff` includes quick demo staff presets).
- **`medalert_landing_page.html`**: Standalone product marketing landing page with an interactive 3-tab preview.

### Assets & Client Logic
- **`css/style.css`**: Responsive styles and design tokens.
- **`js/store.js`**: Persistent `localStorage` state engine, seed data, CRUD operations, and client-side CSV export.
- **`js/layout.js`**: Shared header, mobile bottom nav, footer, toast notifications, SVG icons, and interactive modals.
- **`js/app.js`**: Page controllers and reactive UI rendering.

## Run Locally

Serve the folder with any static HTTP server (or open via XAMPP Apache):
```bash
npx serve .
```
Open `http://localhost:3000/` in your browser.
