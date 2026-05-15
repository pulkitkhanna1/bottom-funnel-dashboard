# Bottom Funnel Dashboard

This is a live dashboard for monitoring bottom-funnel performance metrics, synced with Google Sheets and Supabase.

## Features
- **Live Metrics:** Fetches data from Google Sheets via JSONP.
- **Real-time Sync:** All annotations and manual entries are synced to Supabase.
- **Admin Panel:** Protected by password (default: `PASSWORD`).
- **Extended Metrics:** High-resolution view of all columns in the source sheet.

## Setup Instructions

### 1. Supabase Initialization
Run the following SQL in your Supabase project's SQL Editor:
```sql
create table admin_store (
  id bigint primary key,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

insert into admin_store (id, data) values (1, '{}');
```

### 2. Configuration
Open `index.html` and update these constants:
- `SHEET_ID`: Your Google Sheet ID.
- `GID`: The specific Tab ID.
- `SB_URL` & `SB_KEY`: Your Supabase connection details.

### 3. Deployment
Simply host the `index.html` file on GitHub Pages, Vercel, or any static host.
