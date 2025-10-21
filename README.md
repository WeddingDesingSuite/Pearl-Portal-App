# Pearl Portal — Client-Facing Starter (Survey-first MVP)

This starter gives you:
- Home page with “Start survey”
- Survey page (all multiple choice) — posts to Supabase through a secure serverless API route
- Placeholder pages for Attire and Reception tools
- Zero personal info collected

## How to deploy (no coding tools needed)

### 1) Create a GitHub repo
- Go to github.com → New repository → name it `pearl-portal-app`
- Click “Upload files” → drag the **contents of this folder** (not the folder itself) into GitHub → Commit

### 2) Deploy on Vercel
- Go to vercel.com → New Project → Import from GitHub → select `pearl-portal-app`
- When it asks for Environment Variables, add these:
  - `NEXT_PUBLIC_SUPABASE_URL` = (from Supabase → Settings → API → Project URL)
  - `SUPABASE_URL` = same as above
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY` = (from Supabase → Settings → API → anon key) (not required yet, but set it)
  - `SUPABASE_SERVICE_ROLE_KEY` = (from Supabase → Settings → API → service_role key) **do not share publicly**

- Click Deploy. Vercel will give you a live URL like `https://your-app.vercel.app`

### 3) Test
- Visit `/survey` on your live URL, answer the questions, tick both consent checkboxes, click “Unlock tools”.
- If successful, you’ll see “Thanks! Survey saved…” and it will redirect to /attire.

### 4) See your data
- In Supabase → Table editor → respondents → you’ll see new rows appear.

## Notes
- The survey data is inserted on the server (API route) using `SUPABASE_SERVICE_ROLE_KEY`, so you don’t need to create row-level security policies for anonymous users.
- Next steps: build the actual Attire and Reception tools and save those into `attire_looks` and `reception_mockups`.
