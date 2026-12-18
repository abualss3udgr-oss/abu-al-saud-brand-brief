# ABU AL-SAUD — Interactive Brand Identity Brief
Arabic-first bilingual client onboarding with 11 questionnaire sections, local autosave, IndexedDB image references, review, browser print-to-PDF, JSON export, optional Supabase submission, and a role-restricted studio dashboard.

## Run locally
Serve this directory with a static HTTP server. Opening index.html directly may restrict browser storage APIs.

## Supabase
- config.js contains the project URL and browser-safe Publishable key. Publishable keys are intended to be public; never put a Secret/service_role key in frontend files.
- Run supabase/schema.sql in Supabase SQL Editor.
- In Supabase Dashboard → Authentication → Users, set the studio account app_metadata to {"role":"studio_admin"}. Do not use user_metadata for authorization.
- Only studio_admin accounts can read submissions and private image objects. Public visitors can submit briefs and upload reference images.
- Add CAPTCHA / edge-function rate limiting before broad public distribution.

Draft answers save in localStorage and image blobs in IndexedDB on the current browser/device. Cloud success is shown only after Supabase confirms the insert. If cloud configuration is unavailable, local drafting, navigation, language switching, print and JSON export remain available.

PDF export uses the browser print dialog; choose Save as PDF. Arabic shaping and font output depend on browser-loaded or installed fonts. Qahwa Arabic and Berlin Sans FB are referenced but their original licensed font files were not in the repository. Cairo is loaded as an Arabic fallback. The original logo and reference PDF were also not found in the repository or searched file library; the UI therefore uses the saved palette and a typographic name treatment instead of fabricating a logo.
