# Activity Archive — online version

This is a static portfolio connected to Supabase. Visitors can read all activities and view their photos. Only the signed-in administrator can add, edit, or delete entries. Every saved activity is public.

## What is included

- Public activity archive with search and category filter
- Admin email/password login
- Add, edit, and delete activity entries
- Multiple photo uploads per activity, with image lightbox
- Online database and public image storage
- Responsive design for desktop and mobile

## 1. Create a Supabase project

1. Create a project at https://supabase.com/.
2. Open **Project Settings → API** (or the project's API keys page).
3. Copy the **Project URL** and the **publishable key** (or legacy `anon` key).
4. Open `index.html` and replace these two values near the start of the script:

   ```js
   const SUPABASE_URL = 'PASTE_SUPABASE_PROJECT_URL_HERE';
   const SUPABASE_ANON_KEY = 'PASTE_SUPABASE_PUBLISHABLE_OR_ANON_KEY_HERE';
   ```

   Use only the publishable/anon key in this front-end. **Never paste a `service_role` or secret key into the website.**

## 2. Create your administrator account first

1. Open **Authentication → Users** in the Supabase dashboard.
2. Add a user with your own email and a strong password.
3. Copy that user's **UUID** from the user details.
4. In **Authentication → Sign In / Providers**, disable public sign-ups if the dashboard has them enabled. The admin account is created from the dashboard, not through the public website.
5. If email confirmation is required, confirm the account in the dashboard or follow the confirmation email.
6. The website's **Admin login** button signs in with this email and password.

## 3. Create the database table and security policies

1. Open `supabase-setup.sql` in a text editor.
2. Replace **every** occurrence of `YOUR_ADMIN_USER_UUID_HERE` with the UUID copied in the previous step. Keep the single quotes around the UUID in the SQL.
3. In Supabase, open **SQL Editor → New query**, paste the edited SQL file, and run it.

This creates the `activities` table, enables Row Level Security, and creates the `activity-photos` public bucket. Public visitors can read all activities and images. Database writes and photo uploads are restricted to the one admin UUID you configured. Keep public sign-ups disabled.

The website contains no public account-creation form. Still, disabling public sign-ups in Supabase is an important extra safeguard.

## 4. Test locally

Because the app uses JavaScript modules, open it through a local static server rather than opening `index.html` as a `file://` URL. If you have Python installed, open Terminal in this folder and run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## 5. Publish it on GitHub Pages

1. Create a GitHub repository, e.g. `activity-archive`.
2. Upload `index.html` (and optionally this README/SETUP guide).
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The public URL will appear on the Pages settings screen.

Add that exact public URL to Supabase **Authentication → URL Configuration → Site URL**. If you test locally, add `http://localhost:8000` to the allowed redirect URLs as well if Supabase asks for it.

## Photo notes

- Multiple image files can be selected in one upload.
- Each image is limited to 8 MB in this starter version.
- Uploaded photos are public because all activities and their images are public.
- Only upload images you have permission to publish. Avoid IDs, private academic records, private email addresses, home addresses, or photos containing other people's personal information without permission.
- Removing a photo from an entry removes it from the entry's displayed photo list. In this starter version, the old storage object is not automatically deleted, so clean up unused files from **Storage → activity-photos** if needed.

## Important security model

- The browser uses the public publishable/anon key only.
- Row Level Security policies in `supabase-setup.sql` restrict database writes to authenticated users and their own rows.
- The database table and storage bucket are public-read by design because you requested that every activity and its photos be public.
- This is a practical starter project, not a substitute for reviewing security policies before collecting sensitive information.
