# Dharti — Protect Nature. Report Issues.

Dharti (meaning Earth in Hindi) is a simple environmental reporting web app. It lets citizens pin local ecological issues (like garbage dumps, water issues, open burning) on an interactive map, upload photos, and upvote reports to get them resolved.

The app uses **Vite** for the frontend and is backed by **Supabase** for database, real-time sync, and image storage.

---

## Features

* **Interactive Map**: View all reported issues on a Leaflet map. Click any pin to see details, photos, and upvotes.
* **Easy Reporting**: Locate issues automatically using browser geolocation, or just click on the form's map to drop a pin.
* **Photo Uploads**: Upload proof of issues directly to Supabase Storage.
* **Dashboard Stats**: Real-time charts and analytics showing category breakdowns and issue trends.
* **Upvoting**: Community upvoting to raise visibility for urgent issues.
* **Demo Mode**: If you don't connect a database, the app automatically runs in "Demo Mode" using your browser's local storage so everything still works.

---

## Getting Started

### 1. Run it Locally

Clone the repo, install dependencies, and start the development server:

```bash
# Install packages
npm install

# Start local dev server
npm run dev
```

Open [http://localhost:5173/](http://localhost:5173/) in your browser.

---

### 2. Database Setup (Supabase)

To connect this to a real backend:

1. Create a free project on [Supabase](https://supabase.com).
2. Go to the **SQL Editor** tab in your Supabase dashboard and run this query to set up the table, public storage bucket, and rules:

```sql
-- Create reports table
create table public.reports (
  id text primary key,
  category text not null,
  city text not null,
  address text not null,
  description text not null,
  severity text not null,
  status text not null default 'Pending',
  name text not null,
  latitude double precision not null,
  longitude double precision not null,
  upvotes integer not null default 0,
  "createdAt" timestamp with time zone default timezone('utc'::text, now()),
  "imageUrls" text[] default '{}'
);

-- Disable Row Level Security for testing
alter table public.reports disable row level security;

-- Create reports storage bucket
insert into storage.buckets (id, name, public) 
values ('reports', 'reports', true)
on conflict (id) do nothing;

-- Allow public access to reports bucket
create policy "Allow public access to reports bucket" 
on storage.objects for all 
using (bucket_id = 'reports') 
with check (bucket_id = 'reports');
```

3. Go to **Settings ➔ API** on your Supabase dashboard.
4. Copy the **Project URL** and the **anon/public API key**.
5. Open your local running app, click the settings gear (⚙️) on the top right (if visible), paste the credentials, and click **Save & Connect**.

---

## Deployment & Environment Variables

If you are deploying this to Vercel/Netlify, you should add these environment variables in your deployment dashboard:

* `VITE_SUPABASE_URL`
* `VITE_SUPABASE_ANON_KEY`
