# KANTH 2.0 — Free public habit tracker

A responsive, dark/light personal growth dashboard designed for GitHub Pages + Supabase. Anyone can create an account using Google or email. Daily logs and custom habits are private to each account and sync across devices.

## What's included

- Responsive dashboard with your time-blocked daily routine.
- Google OAuth and email/password registration/sign-in.
- Per-user daily logs, water tracker, reflection and custom habits.
- Cross-device sync using Supabase Realtime.
- Dark and light themes.
- Export a daily report as a text file.
- Row Level Security (RLS) on every user-data table.
- No service-role key or server secret in the frontend.

## 1. Create a Supabase project

1. Create a free project at <https://supabase.com/>.
2. Open **Project Settings → API** (or **Data API**) and copy the **Project URL** and the browser-safe **anon/public** or **publishable** key.
3. Open `config.js` and replace the two placeholders:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
4. Never use the `service_role` / secret key in `config.js`, GitHub, or browser code.
5. Open **SQL Editor → New query**, paste all of `supabase-schema.sql`, and run it.

## 2. Configure authentication

### Email/password

1. In Supabase, open **Authentication → Providers → Email** and ensure Email is enabled.
2. Leave email confirmation enabled for a public launch. Configure SMTP/custom email delivery before inviting a large audience; Supabase's default email service is intended for limited testing.
3. Ensure new user signups are allowed in **Authentication → Settings**.

### Google sign-in

1. In Supabase, open **Authentication → Providers → Google** and enable it.
2. Create an OAuth 2.0 Client ID in the Google Cloud Console.
3. Add the Supabase callback URL shown on the Google provider setup page (usually `https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback`) as an **Authorized redirect URI** in Google Cloud.
4. Copy the Google Client ID and Client Secret into the Supabase Google provider settings and save.
5. In Google Cloud, configure the OAuth consent screen and add authorized domains as required by Google's current verification/testing rules.

### Site and redirect URLs

In **Authentication → URL Configuration**:

- Set **Site URL** to your published GitHub Pages URL, for example `https://YOUR-USERNAME.github.io/kanth-2-0/`.
- Add that exact URL to **Redirect URLs**.
- For local testing, optionally add `http://localhost:5500/**` and use a local static server.

## 3. Deploy to GitHub Pages

1. Create a public repository named `kanth-2-0` (or your chosen name).
2. Upload `index.html`, `config.js`, `supabase-schema.sql`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
5. Wait for GitHub Pages to publish the site.
6. Add the final published URL to Supabase **Authentication → URL Configuration** as described above.

## 4. Test before sharing publicly

1. Open the published site and create a test account with email.
2. Confirm the email if confirmation is enabled, then sign in.
3. Tick a habit and add a custom habit.
4. Open the site on a second device/browser and sign in with the same account. Confirm the changes appear.
5. Create a second test account and verify it cannot see the first account's data.
6. Test Google sign-in after completing the Google OAuth configuration.

## Privacy and security model

- The browser uses only the Supabase anon/public or publishable key. That key is designed to be public; it is safe only because RLS is enabled and correctly configured.
- `daily_logs` and `user_settings` have RLS enabled. Policies compare each row's `user_id` with `auth.uid()` for every read/write/delete operation.
- There is no anonymous policy for private data. Visitors can load the app but must sign in to sync private information.
- Account deletion in Supabase Auth cascades to that user's rows in both tables.
- Do not disable RLS or expose a service-role key.

## Free-tier notes

GitHub Pages and Supabase both offer free tiers, but neither promises unlimited traffic, storage, email delivery or realtime usage. Supabase free projects may pause after inactivity and have quotas. Review current pricing/limits before a larger public launch. GitHub Pages is intended for static sites and should not be used as a general-purpose commercial SaaS host. This project is a static frontend with Supabase as its backend.

## Local preview

Because the app uses ES modules, open it through a local static server rather than `file://`. For example, with Python installed:

```bash
python -m http.server 5500
```

Then open <http://localhost:5500> and add that redirect URL in Supabase while testing.


## Social footer links
The bottom social bar is in `index.html`. Replace the placeholder URLs for your personal Instagram, WhatsApp number and LinkedIn profile before publishing. The GitHub icon already points to `github.com/kailashnatarajan`. The second Instagram icon is set to `RELOADING_CLAN`; update it if you want a different profile.
