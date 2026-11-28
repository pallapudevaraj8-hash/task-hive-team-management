# Task Hive — Team Management System

Responsive team workspace based on the A9 Task Hive presentation. HTML, CSS, JavaScript, optional Supabase Auth/PostgreSQL backend, Vercel static deployment. No npm dependencies. Demo uses fictional people rather than personal details from the presentation.

## Run locally
Install Node.js 18+ and open this folder in VS Code. Run `npm start`, then visit http://localhost:3000. Choose **Explore as manager** or **Explore as team member**. Demo data stays in your browser; role switching is a demonstration, not real authentication.

## Features
Manager: create, assign, edit, delete tasks; set priority, deadline and milestone. Member: view workspace tasks and change status only on assigned tasks. Kanban drag/drop, search, list, calendar, task comments, chat, attachments up to 1 MB, @mention text, workload reports, activity and overdue reminders, CSV export.

Cloud mode: signup/signin, workspace creation, invitation codes, PostgreSQL RLS and role checks. Updates are polled approximately every five seconds when the app is open and not editing. Reminders are in-app only, not background/email/push. Read indicators are browser-local. @mentions are plain text; external links to GitHub, Slack and Google Workspace do not sync data. Demo and cloud data are separate.

## Enable real shared accounts and persistent data
1. Create a Supabase project at https://supabase.com/dashboard.
2. Open SQL Editor, paste all of `database/schema.sql` and run once in a fresh project.
3. Copy the project URL and browser-safe publishable or legacy anon key from the project API settings. Fill `url` and `anonKey` in `config.js`. **Never use a service-role/secret key.** Public keys are suitable for browsers only with correct RLS policies.
4. In Authentication > URL Configuration, set Site URL to your production Vercel address and configure redirects as needed. Keep email confirmation enabled for public use. Users confirm email and then sign in. Configure SMTP if necessary.
5. Create an account and workspace. This account is the manager. From Team > Invite member, share the code privately. A teammate signs up with another account and joins using that code.
6. Verify with two different browser profiles: member cannot create/delete/edit tasks or move someone else's tasks. Verify a third account in a separate workspace cannot see your data. Cloud setup needs testing before real use. This is an educational MVP; avoid sensitive files. Attachments are stored as base64 in PostgreSQL, visible within the workspace. One account belongs to one workspace; chat loads the latest 200 messages and activity the latest 100.

## Public GitHub repository
Create a new **public**, empty repository at https://github.com/new named `task-hive-team-management`. Do not initialize it with a README. Open terminal in extracted folder (replace YOUR_USERNAME):

```sh
git init
git add .
git commit -m "Build Task Hive team management system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/task-hive-team-management.git
git push -u origin main
```

Authenticate to GitHub when prompted. Alternatively upload extracted project files/folders via GitHub web interface, not the ZIP itself. Never share passwords or tokens in chat.

## Public Vercel deployment
1. Open https://vercel.com/new and sign in with GitHub.
2. Import the repository. Framework preset **Other**. Root directory: repository root. Build Command: `npm run build`. Output Directory: `dist` (already set in vercel.json). This is a static site; the local Node server is not a Vercel function.
3. Click Deploy. Use the generated production `*.vercel.app` domain. Verify in incognito that the site is publicly accessible (adjust production deployment protection if necessary/allowed).
4. For cloud mode, update `config.js` with browser-safe credentials, commit/push, and set the Supabase Site URL to the actual domain.

## Tests
`npm test` syntax checks. `tests/browser_test.py` is a browser smoke test using Python Playwright and Chromium. Run `npm start` in another terminal. Live Supabase and Vercel require connected accounts and are not validated here. Browser test was blocked by the build environment browser navigation policy; syntax checks and static build succeeded.

## Before production use
Review database grants/RLS and auth configuration, invitation rotation, audit and retention controls, pagination, file scanning, rate limiting, automated reminders, accessibility and security testing. This is not a production-certified system.
