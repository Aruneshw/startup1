# Team Zero Gravity Supabase Setup

Your client-side config is already added in [supabase-config.js](/mnt/FDrive/zero_gravity/supabase-config.js):

```js
window.ZERO_GRAVITY_SUPABASE_CONFIG = Object.freeze({
  url: "https://pmytmilrzojhhwfaatxf.supabase.co",
  anonKey: "YOUR_PROJECT_ANON_KEY",
  profilesTable: "zg_profiles",
  enquiriesTable: "zg_client_problem_statements",
  memberInterestTable: "zg_member_interest",
  memberDirectoryTable: "zg_team_directory",
});
```

Do not put the service-role key in frontend files. Keep it only in Supabase secrets or server-side code.

## Google Auth setup

You do not need to give the website any Google key directly. Instead, create a Google OAuth app and paste the Google Client ID and Client Secret into the Google provider inside Supabase Auth.

Use these values while configuring Google:

- Authorized JavaScript origin for local testing: `http://localhost:8000`
- Supabase callback URL: `https://pmytmilrzojhhwfaatxf.supabase.co/auth/v1/callback`

In Supabase Dashboard:

- Go to `Authentication` → `Sign In / Providers` → `Google`
- Paste the Google Client ID and Client Secret
- Enable the provider

In Google Auth Platform:

- If your OAuth app is still in testing, go to `Audience` and add your Gmail account under `Test users`
- Only those test users can sign in until the app is published

In Supabase Dashboard URL configuration, add redirect URLs like:

- `http://localhost:8000`
- `http://127.0.0.1:8000`
- `http://localhost:8000/**`
- `http://127.0.0.1:8000/**`
- `https://your-project.vercel.app`
- `https://your-project.vercel.app/**`
- Your final custom production domain and `/**` variant

Because the current site uses the current page path as the redirect target, allowing the `/**` pattern is the safest setup.

## SQL schema

Run [supabase-schema.sql](/mnt/FDrive/zero_gravity/supabase-schema.sql) in the Supabase SQL editor.

That SQL file now creates and updates:

- `zg_profiles`: signed-in user profiles
- `zg_client_problem_statements`: client enquiry submissions
- `zg_member_interest`: Join Us applications, admin review fields, approval status, and public-display fields
- `zg_team_directory`: the public approved-member list shown on the Team page
- `zg_site_metrics`: shared website metrics, including the public visitor counter
- A sync trigger: when an application is approved and marked to show on the team page, it is copied into `zg_team_directory` automatically
- Two RPC functions: `increment_zg_visitor_count()` and `get_zg_visitor_count()`

## Admin approval workflow

After someone submits the Join Us form:

1. Open `zg_member_interest` in Supabase Table Editor.
2. Review the application fields like `skills`, `previous_work`, `team_contribution`, and `motivation`.
3. To show that person on the website, set:
   - `approval_status` = `approved`
   - `show_on_team_page` = `true`
4. Optionally fill these public fields if you want cleaner website output:
   - `public_display_name`
   - `public_role`
   - `public_headline`
   - `public_skills`
   - `public_avatar_url`
   - `display_order`
5. Save the row.

The trigger will automatically add or update that person in `zg_team_directory`, and the Team page will show them in the approved member list.

If you want to hide them again later:

- Set `show_on_team_page` = `false`
- or change `approval_status` away from `approved`

## Edge Functions

You do not need an Edge Function for:

- Google sign-in
- Saving form submissions into Supabase
- Showing `Welcome back, <name>`

You should add an Edge Function later only if you want things like:

- Sending email or WhatsApp notifications when a problem statement is submitted
- Using the service-role key safely on the server
- Spam filtering, CAPTCHA verification, or admin workflows
- Forwarding submissions to Discord, Slack, or another CRM

## Notes

- Google sign-in will show `Welcome back, <user name>` automatically once the keys are added.
- The contact form and the Join Us form both fall back to local browser storage while Supabase is not configured.
- The footer visitor counter uses Supabase when the updated SQL is installed, and falls back to browser storage if Supabase is unavailable.
- Problem statements and Join Us applications are currently set up for public inserts so the forms work normally without forced sign-in.
- If you see `Unsupported provider: provider is not enabled`, go to Supabase `Authentication` → `Sign In / Providers` → `Google`, enable it, and paste your Google Client ID and Client Secret there.
- If you open the site by double-clicking `contact.html`, OAuth will try to redirect to `file://...` and fail. Run the site through `http://localhost:8000` instead.
- Before going live on Vercel, add your exact Vercel domain to both Supabase Auth redirect URLs and Google OAuth allowed origins.
