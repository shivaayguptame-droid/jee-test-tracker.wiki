# JEE Test Tracker

A personal workspace for making every JEE test a clear next step. Use it to record mock-test results, understand mistakes, and decide what to study next.

**Open the tracker:** [JEE Test Tracker](https://shivaayguptame-droid.github.io/jee-test-tracker/)

## What you can do

- Log test scores, subject-wise marks, accuracy, percentile, and notes.
- Keep mistake notes and question images organized by test. Images can be saved first and analyzed later.
- Review performance trends, weak areas, recurring mistakes, and revision priorities.
- Plan study sessions and connect Google Calendar.
- Sign in to sync your tracker account across devices. Each signed-in user's tracker data is kept separate.
- Use optional AI analysis and the separately hosted Claude MCP connector when those services are configured.

## Getting started

1. Open the tracker and create an account or sign in.
2. Choose Add test and enter a JEE mock test's details.
3. Add mistakes as notes or upload question images. Choose whether to run AI analysis now or later.
4. Review your Overview, Analysis, Mistakes, and Schedule sections to find your next study focus.
5. Optionally connect Google Calendar from Schedule.

## Physics Wallah materials

There is no official PW API integration configured in this tracker. If you have a test report, schedule, or solution file that you can download from PW, use the tracker's available import options or enter the results manually. Keep any downloaded course materials within the access terms provided by PW.

## Connected services

### Supabase

Supabase provides account sign-in, cloud data, private mistake-image storage, and Edge Functions. For a new deployment, the matching database schema, Row Level Security (RLS) policies, Storage policies, and required Edge Functions must be set up in the Supabase project.

### Google Calendar

Calendar access is optional and requires the user to authorize the tracker through Google. Calendar OAuth configuration belongs to the app owner; do not add a Google client secret to this public repository.

### AI and Claude MCP

AI analysis and Claude MCP run through separately deployed backend services. The GitHub Pages site is only the browser frontend. The backend must verify the signed-in user and enforce user-scoped access on every request.

## Hosting and releases

The site is published with GitHub Pages from the main branch and repository root. Push a change to main, then wait for the Pages deployment to complete before refreshing the site.

Release Please watches Conventional Commit messages and opens or updates a release pull request. Merge that pull request to publish the release and tag. Examples: feat: add a feature, fix: correct a bug, and docs: update the guide.

## Security and privacy

- The browser uses a Supabase publishable key; database and Storage security depends on correct RLS and access policies.
- Never commit a Supabase service_role key, AI provider key, Google client secret, refresh token, password, or private student data. Keep privileged credentials in server-side secrets.
- Mistake images and test records can contain personal study information. Use private Storage and account-scoped policies.
- Review the permissions requested by Google Calendar and Claude before connecting them.