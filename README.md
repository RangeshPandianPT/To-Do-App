# Task Manager (CodeNest Pro)

Lightweight full-stack task manager built with React + Vite and Supabase.

Features
- Email/password authentication (Supabase)
- Create, read, update, delete tasks scoped to authenticated users
- Simple responsive UI with accessible components

Local setup
1. Copy `.env.example` to `.env` in the project root and fill in your Supabase URL and publishable key.

2. Install dependencies:

```powershell
npm install
```

3. Run the dev server:

```powershell
npm run dev
```

4. Open http://localhost:5173 in your browser.

Server (optional) — local Express API
1. Copy `.env.example` to `.env` and fill SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY.
2. From the project root run the server:

```powershell
npm run server:dev
```

The server listens on port 4000 by default and exposes the following endpoints:
- GET /tasks
- POST /tasks
- PUT /tasks/:id
- DELETE /tasks/:id

The frontend will call these endpoints and forward the logged-in user's Supabase JWT in the Authorization header. Keep your `SUPABASE_SERVICE_ROLE_KEY` secret — it must not be exposed to the browser.

Supabase setup
1. Create a Supabase project: https://app.supabase.com
2. Create a table named `tasks` with columns matching `src/integrations/supabase/types.ts`:
   - id: uuid (primary key, default: gen_random_uuid())
   - user_id: uuid (references `profiles.id`)
   - title: text
   - description: text (nullable)
   - completed: boolean (default false)
   - created_at: timestamp with time zone (default: now())
   - updated_at: timestamp with time zone (optional)

3. Configure authentication (Email/Password) in Supabase Auth settings.

Notes
- Environment variables must be available to Vite via `import.meta.env.VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- This project uses the `@supabase/supabase-js` client in the browser so do NOT use the service role key in the frontend.

What I changed
- Added `.env.example` and `README.md` with run/setup instructions.

Next steps you can ask me to do:
- Add real-time updates using Supabase Realtime or Postgres replication
- Add social login providers
- Add tests and CI

