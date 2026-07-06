# Supabase Setup (Free Tier)

SwingTech can use Supabase for public-ready persistence:

- **Supabase Postgres** stores saved report data, metrics, and media metadata.
- **Supabase Storage** stores uploaded library videos and generated result videos.

If the Supabase environment variables are not set, the app falls back to local
folders (`reports/`, `uploads/library/`, `static/outputs/`) for development.

---

## 1. Create a Supabase Project

1. Go to <https://supabase.com>
2. Sign up / log in
3. Click **New project**
4. Pick the free plan
5. Save the project password somewhere safe

---

## 2. Create the Database Tables

In Supabase, open **SQL Editor** and run:

```sql
create table if not exists public.reports (
  id uuid primary key default gen_random_uuid(),
  type text not null,
  title text not null,
  data jsonb not null default '{}'::jsonb,
  created timestamptz not null default now()
);

create table if not exists public.media_library (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  size bigint not null default 0,
  url text not null,
  storage_path text not null,
  created timestamptz not null default now()
);
```

This stores saved analysis/comparison reports plus saved Media Library videos.

---

## 3. Create the Storage Bucket

1. Go to **Storage**
2. Click **New bucket**
3. Bucket name: `swingtech-videos`
4. Make it **Public**
5. Create the bucket

The app uploads videos to:

```text
swingtech-videos/outputs/
swingtech-videos/media/
```

---

## 4. Get Your Supabase Keys

Go to **Project Settings → API** and copy:

- **Project URL** → `SUPABASE_URL`
- **service_role key** → `SUPABASE_SERVICE_ROLE_KEY`

Use the **service_role** key only on the server (Render environment variables),
never in frontend JavaScript.

---

## 5. Add Environment Variables on Render

In Render:

1. Open your `SwingTracerDemo` web service
2. Go to **Environment**
3. Add:

```text
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
SUPABASE_BUCKET=swingtech-videos
```

4. Save changes
5. Render will redeploy the service

---

## 6. What Changes After Setup

With env vars set:

- Saved Reports use Supabase Postgres instead of `reports/*.json`
- Generated result videos upload to Supabase Storage instead of relying only on
  Render's temporary filesystem
- The app still processes videos on Render's temporary disk, then uploads the
  finished result

---

## Important Public-Launch Note

Right now all saved reports are shared globally. If this becomes a real public
app, the next step is user accounts so each user only sees their own reports.
