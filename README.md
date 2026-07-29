# Legacy Blueprint Platform V2

A fuller single-entry web app prototype for the **Building Wealth and Legacy With AI** ecosystem.

## Included
- `legacy-blueprint-platform.html` — full multi-view prototype
- Onboarding flow
- Login / returning-user flow
- Saved user dashboard
- Interactive workbook save behavior
- Three working calculator screens
- Product architecture planning tab

## Why it is structured this way
The sandbox supports a single primary entry URL best, so this build uses one HTML file with multiple app views. This gives you a realistic product architecture while keeping the prototype easy to deploy on GitHub and Vercel.

## Suggested real stack
- Frontend: Next.js / React
- Auth: Supabase Auth or Clerk
- Database: Supabase Postgres
- Storage: workbook entries, chapter progress, challenge logs, calculator runs
- Messaging: Resend, SendGrid, Twilio, or Customer.io for reminders and re-engagement

## Deployment
### GitHub
1. Create a repository.
2. Upload the files from this folder.
3. Commit to `main`.

### Vercel
1. Import the GitHub repository.
2. Choose framework preset `Other`.
3. Leave build command blank.
4. Set output directory to `.`
5. Deploy.

## Production next steps
1. Convert this prototype into a real React or Next.js codebase.
2. Add authentication and protected routes.
3. Save all user state in a real database instead of browser storage.
4. Expand calculators by chapter.
5. Add book club and Legacy Lane challenge persistence.
6. Build an admin panel for editable prompts and content.
