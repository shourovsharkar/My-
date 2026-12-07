# Orbit Studio — Digital Agency OS

A mobile-first digital agency website with a client portal and owner dashboard. Built as a static site so it can be deployed on **Cloudflare Pages** without a paid build service.

## Included

- Public agency website, service sections, enquiry form and responsive layout
- Supabase email/password authentication (client sign-up and sign-in)
- Client project list, status and progress view
- Project request submission
- Private file upload/download through Supabase Storage
- Owner dashboard for clients, orders and project records
- PDF completion certificate for completed projects
- Live project count and client count from Supabase
- Realtime refresh for project changes
- PWA manifest and basic service worker
- Row Level Security policies in `supabase/schema.sql`

## 1. Configure Supabase

1. Create a free project at https://supabase.com.
2. Open **SQL Editor**, paste all of `supabase/schema.sql`, and run it.
3. Open **Project Settings → API**. Copy the Project URL and `anon` / publishable key.
4. Open `app.js` and replace:
   - `https://YOUR_PROJECT_ID.supabase.co`
   - `YOUR_SUPABASE_ANON_KEY`
5. In Supabase **Authentication → URL Configuration**, add your Cloudflare Pages URL to Site URL and Redirect URLs. During local testing add `http://localhost:5500/**`.
6. Under Authentication → Providers → Email, decide whether email confirmation is required. Keep confirmation enabled for a public site if you can configure SMTP.

### Make your account the owner/admin

1. Sign up through the website using your own email.
2. Confirm your email if Supabase requires it.
3. In Supabase SQL Editor run this statement with your actual email:

```sql
update public.profiles
set role = 'admin'
where email = 'YOUR_LOGIN_EMAIL';
```

4. Sign out and sign in again. The **Admin desk** menu should appear.

Do not share your Supabase `service_role` key. The website uses only the public anon/publishable key; database access is controlled by RLS.

## 2. Run locally

Because this is a static site, no Node.js build is needed.

- Install VS Code and the **Live Server** extension, or use any static file server.
- Open this folder and serve it at `http://localhost:5500`.
- Open the local URL in your browser.
- Sign-up and database features work only after Supabase is configured.

## 3. Deploy with GitHub + Cloudflare Pages

1. Create a **new, empty GitHub repository** named `digital-agency-os`.
2. Upload all files and folders from this project to the repository root. Do not upload only the ZIP file.
3. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select your repository.
5. Framework preset: **None**. Build command: leave empty. Build output directory: `/` (repository root).
6. Deploy. Add your final `https://...pages.dev` URL to Supabase Auth URL Configuration.
7. Add a custom domain later if you own one.

## 4. Replace demo content before launch

Open `app.js` and update `brandName` and the four social URLs. Edit the brand name and copy in `index.html`. Replace the illustrative work samples with real, permission-cleared case studies. The public statistics show database counts; no invented client totals or satisfaction percentage is displayed.

## Current starter limitations

- This is a functional starter foundation, not a finished enterprise SaaS product.
- The owner dashboard includes project and incoming-request management. Add project updates/testimonial moderation and advanced reporting as a next iteration.
- The project file upload is currently attached to the signed-in user's workspace. The schema supports optional project association; a future enhancement can add a project selector.
- Certificate PDFs are generated in the browser after a project is marked `Completed`; they are not digitally signed.
- The contact form stores leads in Supabase. Configure a trusted email notification service/Edge Function if you want automatic email alerts.
- Supabase and Cloudflare free plans have quotas and may change; heavy traffic, storage or email volume can require a paid plan.
- Third-party CDN scripts and Google Fonts require an internet connection. For strict offline operation, self-host these assets.

## Security checklist

- Never put the Supabase service-role key in `app.js`.
- Keep RLS enabled.
- Promote only your own account to `admin`.
- Configure email confirmation and strong passwords.
- Review Supabase Auth redirect URLs before launch.
- Use real client permission before publishing testimonials or portfolio materials.
