# ABU AL-SAUD — Brand Identity Brief

Arabic-first, responsive client onboarding brief with 11 sections, local autosave, IndexedDB reference uploads, review/print-to-PDF, optional Supabase submission, and a private studio dashboard.

## Run locally
Open `index.html` or serve this folder with a static server. Supabase features require `config.js` setup.

## Supabase setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in SQL Editor.
3. Put the Project URL and browser-safe Publishable key into `config.js` (`supabaseAnonKey` is the existing variable name used by the client code).
4. Create your studio Auth user. Do not expose secret/service-role keys in browser files.
5. Ensure signup is disabled after creating your own account, and review RLS policies before public launch.

## Deploy to Vercel
Upload this folder using Vercel's supported deployment workflow or connect its Git repository. `index.html` is at the project root; no build step is required. The `vercel.json` contains static hosting headers.

## Data and limitations
- Text responses and section position save in localStorage on the same browser/device.
- Image blobs save in IndexedDB on the same browser/device until successful submission.
- On submit, attachments upload to the private Supabase Storage bucket and the brief row is inserted into `brief_submissions`.
- If Supabase is not configured, the app explicitly reports that online submission is unavailable; it does not claim central delivery.
- PDF export uses the browser print dialog; select “Save as PDF”.
- Qahwa Arabic and Berlin Sans FB font files were not supplied. The CSS requests these fonts first and falls back to Cairo/Arial. Add licensed font files to `assets/fonts` and define `@font-face` to ensure exact typography.
- Add CAPTCHA/rate limiting before public distribution.

See `FUNCTIONALITY-AUDIT.md` for inspected areas, fixes, tests and remaining limitations.
