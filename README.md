# PolarAI

A personal AI coach built on my own wearable, gym and nutrition data.

Every morning at 08:00 (Ljubljana time), the data from my **Polar Loop**, my **Hevy** workouts and my **Lose It** food log is synced into a **Supabase** Postgres database. Claude reads those tables and coaches me on sleep, training and food using my real numbers.

**Live project page:** https://vidovc.github.io/PolarAI/

## How it works

- **Polar + Hevy (pull):** a `pg_cron` job calls the `polar-sync` edge function daily. It fetches six Polar AccessLink endpoints (sleep, nightly recharge, activity, exercises, cardio load, SleepWise) and all Hevy workouts. It maps the data to flat tables, upserts it by date or id, and logs every run.
- **Lose It (push):** Lose It has no public API, so its daily email report goes to a Make mailhook. Make posts the data to the token-protected `loseit-ingest` edge function, which writes daily totals, individual foods and weight.
- **History:** 1,281 days of nutrition and 463 weigh-ins (back to 2023) were imported from a full Lose It export.

## Problems solved

- Duplicate SleepWise entries per night broke the upsert for months. They are now deduplicated per date: primary sleep beats a nap, history beats a prediction, and valid beats an estimate.
- Each data source syncs in its own try/catch, so a Polar 503 or a Hevy 429 no longer loses the rest of the day's data.
- The Polar Loop stores runs as `OTHER`, so runs are identified by duration and heart rate instead.

Built with Claude, Supabase and Make.
