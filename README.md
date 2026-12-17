# OpenSchool — Learning Without Barriers

An installable Progressive Web App (PWA) starter for a multilingual, online/offline virtual school. This project is separate from the uploaded AWAI business app.

## Included in this prototype

- Responsive learner dashboard and course library.
- Sample lessons in Mathematics, Science, ICT, Languages and Business.
- Simple lesson quizzes and local progress tracking.
- Fee-support request workflow: full waiver, partial support, sponsorship, instalments, device/data support.
- A pay-what-you-can / open-access model: core sample lessons are not paywalled.
- Interface language selector (English, Luganda, Kiswahili, French, Arabic, Spanish) with starter navigation translations.
- Learning-language preference selector including Ugandan and international languages.
- Local discussion board, role preview and school setup checklist.
- PWA manifest and service worker for installability and app-shell caching.
- Local browser storage for demo progress, posts and support requests.

## Run locally

A service worker requires localhost or HTTPS. Do not open `index.html` directly using `file://`.

### Option A — Python

```bash
cd open-school-pwa
python -m http.server 8080
```

Open `http://localhost:8080`.

### Option B — VS Code

Open the folder in VS Code and run it with a local development server extension, or use the Python command above.

### Option C — XAMPP

Copy the `open-school-pwa` folder into your XAMPP `htdocs` directory, start Apache, then open:

`http://localhost/open-school-pwa/`

## Install on a device

Visit the deployed HTTPS URL (or localhost for development) in a supported browser. Choose **Install app** or the browser menu's **Install / Add to Home Screen** option. The app can then launch in its own window. Users must visit online once before the service worker can cache the app shell.

## Important: prototype vs production

This is a working front-end prototype, not a complete production school information system. Local browser storage is not a secure database and does not sync between devices. Demo role switching is not authentication. Support requests are not sent to a school. No real fees are collected. There is no live video classroom, grading service, verified teacher portal, safeguarding workflow or cloud backup yet.

Before enrolling real learners, implement:

1. Secure authentication, password reset, multi-factor options and verified role-based access (learner, guardian, teacher, tutor, school admin, platform admin).
2. A hosted database with row-level security, audit logs, backups, encryption, retention/deletion policies and consent management.
3. Server-side fee assistance case management, human review, transparent eligibility rules, appeals and donor/sponsor accounting. Do not expose a learner's hardship status to classmates.
4. Curriculum mapping by country, grade, examination board and school year; qualified content review; teacher assignment and attendance.
5. Translation workflow with native-speaker review, right-to-left support, captions, transcripts and accessible content.
6. Offline data queue with conflict resolution and secure sync when connectivity returns. Cache licensed materials only with permission.
7. Live classes, assignment submission, assessments, results, messaging and safeguarding/moderation tools.
8. Payment provider integration only for optional fees/donations, with receipts and clear no-payment access rules.

## Suggested architecture for the next phase

- Frontend: this PWA (can later migrate to React/Vue without changing the product principles).
- Backend: Supabase/PostgreSQL or a managed equivalent, with strict row-level security.
- Storage: private object storage for approved lesson files, with signed URLs.
- Live lessons: a provider such as Jitsi/BigBlueButton or a hosted classroom service, subject to bandwidth and safeguarding review.
- Translation: reviewed translation catalogue and contributor workflow; AI translation can draft but must not be the final authority for exams or safety-critical content.
- Payments: optional donations/sponsorship and institution billing; never make a learner's access to core learning depend on immediate payment.

## Folder structure

- `index.html` — application interface
- `app.js` — demo data, navigation and local interactions
- `sw.js` — offline app-shell cache
- `manifest.webmanifest` — installable app metadata
- `assets/icon.svg` — app icon
- `supabase/schema.sql` — proposed production database schema (review and adapt before deployment)
