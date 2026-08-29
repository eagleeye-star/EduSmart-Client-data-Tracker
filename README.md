# EduSmart Schools Tracker — Deployment Guide

## 1. One-time database setup (Supabase)

You're reusing your existing EduSmart Supabase project — no new project needed.

1. Open your Supabase project → SQL Editor
2. Run `012_schools_tracker.sql` (included in this package)
3. Go to **Authentication → Users → Add User**
   - Email: `edusmart.tracker.admin@gmail.com` (must match exactly — this is hardcoded in the app)
   - Password: `EagleEyE@2026`
   - **Auto Confirm User: ON** (important — otherwise it'll wait on a confirmation email nobody will read)
4. Copy the new user's UID from the dashboard (click into the user, copy the UUID shown)
5. Back in the SQL Editor, run:
   ```sql
   insert into tracker_admins (user_id) values ('paste-the-uid-here');
   ```

That's it — this is what actually protects the data. The password box in the app is just the UI; this step is what makes it real.

## 2. Deploy to Vercel

1. Push this folder (`index.html` + `vercel.json`) to a GitHub repo
2. In Vercel: **New Project** → import that repo
3. Framework preset: **Other** (it's a static HTML file, no build step needed)
4. Deploy

That's the whole deployment — no environment variables needed, since the Supabase URL and anon key are safe to be public (the same way they already are in EduSmart itself — real protection comes from the `tracker_admins` RLS policy you just set up, not from hiding this key).

## 3. Using it

Go to your Vercel URL, enter password `EagleEyE@2026`, and you're in. Change the password anytime from Supabase → Authentication → Users → (your user) → Reset Password.

## Security note

This repo is safe to make public. The anon key embedded in `index.html` only ever grants what the `tracked_schools` RLS policy allows — and that policy requires being logged in as the specific admin account you created in step 1. A regular EduSmart customer school's own device login (which uses the same Supabase project) is explicitly blocked from this data — tested directly against the database before shipping this.
