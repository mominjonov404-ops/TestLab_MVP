# TestLab MVP

TestLab is a mobile-friendly teacher test platform connected to the existing Supabase project.

## Included
- Teacher email sign-up/sign-in
- Test builder with multiple-choice questions
- One-time public test link
- Student name entry and anonymous test-taking
- Server-side answer scoring (answer keys are never returned to the public test page)
- Teacher results, leaderboard, announcement text generator
- Irreversible close/archive behavior
- Manual Pro payment submissions with private receipt storage
- Admin payment review, subscription activation, card method management and plan pricing
- Admin allowlist: mominjonov404@gmail.com

## Supabase connection
The browser config uses the project's public URL and publishable key. No service-role key is included in the frontend.

Project URL: https://fbrozejtidtohgmeroep.supabase.co

## Admin setup
1. Open the site.
2. Register using mominjonov404@gmail.com.
3. Verify that email using the confirmation email.
4. Sign in. The database checks the verified email and grants admin access automatically.
5. Choose your own private password during sign-up. Do not share it.

If the email was already registered, use the existing password and sign in.

## Hosting
This is a static website. Upload `index.html`, `styles.css`, `app.js`, and `config.js` to a static host such as Cloudflare Pages. Keep all four files in the same root folder. No build command is required.

## Important limitations before public launch
- The public test attempt key is stored in the browser. It prevents accidental repeat submissions on the same browser, but it is not strong identity verification; a student can bypass it by switching browser/device or clearing local storage. Use verified student accounts or teacher-issued codes if strict one-attempt-per-student enforcement is required.
- Payments are manual bank transfers. A submitted receipt is not proof of cleared funds; the admin must verify it against the bank account before approving. The app does not charge cards or process bank payments automatically.
- Use an adult/guardian to manage real payment accounts, legal/business obligations and customer support while you are under 18.
- Before public launch, add rate limiting, bot protection, backup policy, privacy/retention notice and test the full flow with dummy accounts.
