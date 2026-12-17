# Activity Archive — online portfolio starter

See **SETUP.md** for the complete setup guide. The site uses Supabase for the online database, admin sign-in, and photo storage, and can be hosted on GitHub Pages.

1. Configure the project URL and public publishable/anon key in `index.html`.
2. Create your admin user in Supabase Authentication and copy its UUID.
3. Replace `YOUR_ADMIN_USER_UUID_HERE` throughout `supabase-setup.sql` with that UUID, then run the SQL in Supabase SQL Editor.
4. Test with `python3 -m http.server 8000`.
5. Publish the files using GitHub Pages.

Every saved activity and all attached photos are public. Do not upload private information. Never put a service_role/secret key in `index.html`.
