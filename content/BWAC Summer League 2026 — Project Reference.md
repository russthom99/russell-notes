# BWAC Summer League 2026 — Project Reference

## Live Site
https://bwacstandings.netlify.app

## Admin Password
BWAC2026

## Tech Stack
- Frontend: Single HTML file (vanilla JS, no framework)
- Backend: Netlify serverless function (netlify/functions/data.js)
- Database: Supabase (PostgreSQL, free tier)
- Hosting: Netlify (free tier)
- Storage keepalive: cron-job.org (pings every 3 days)

## Key Credentials
- Supabase URL: https://veweehyirrzhypbgcsas.supabase.co
- Supabase anon key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InZld2VlaHlpcnJ6aHlwYmdjc2FzIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzMzOTczOTksImV4cCI6MjA4ODk3MzM5OX0.S02NYfrQ1J1jhzVNH7q6AyIylR4SKnvw8I2ZO4fRraQ
- Supabase dashboard: https://supabase.com (sign in → bwac-league project)
- Netlify dashboard: https://app.netlify.com/projects/bwacstandings
- Cron job: https://cron-job.org (pings /.netlify/functions/data every 3 days)

## Database
- Table: kv (two columns: key text primary key, value text)
- Two rows: key="anglers", key="results"
- RLS enabled with two policies: allow_read (SELECT) and allow_write (ALL)

## Local Testing
cd "/Users/russell/BWAC Summer League Standings/bwac-app"
node server.js
Open: http://localhost:8888
(uses local data.json, NOT Supabase)

## Deploying to Netlify
cd "/Users/russell/BWAC Summer League Standings/bwac-app"
netlify deploy --prod

## Testing the Live Function
curl -s https://bwacstandings.netlify.app/.netlify/functions/data

## File Structure
bwac-app/
  index.html                      — full single-page app
  server.js                       — local test server (node server.js)
  data.json                       — local data store (not used on live site)
  netlify.toml                    — Netlify build config
  package.json                    — no dependencies
  netlify/functions/data.js       — serverless function (Supabase read/write)

## Scoring Rules
- Only top 10 weights score points
- 1st=10pts, 2nd=9pts ... 10th=1pt
- Ties share the higher score, next position skipped
- Tied weights beyond 10th position = 0 points
- Members only (Guests excluded from standings)

## Best 10 League
- Top 10 results from the season
- Minimum 3 Away Days must be included
- Tries combinations of 3-6 AD events, takes highest total
- Tiebreaker: most wins (10-point scores)

## Away Day Championship
- Best 4 Away Day results
- All members who have fished at least 1 AD appear
- Tiebreaker: most AD wins (10-point scores in AD events)

## 2026 Events (16 total: 6 AD, 10 SL)
e01 Annual Senior Match – Bowes Lak       05 Apr 2026  AD
e02 Match Lake Open – Whittledene         19 Apr 2026  SL
e03 Hebron Open Match                     03 May 2026  SL
e04 Sessay Cedar Open                     17 May 2026  AD
e05 Hebron Away Day                       31 May 2026  SL
e06 Steve Freer Dissington Trophy         14 Jun 2026  SL
e07 Brafferton F1 Summer Shield           28 Jun 2026  AD
e08 High Stand – Sir David Burnett        12 Jul 2026  SL
e09 Whittledene Match Lake Pairs          26 Jul 2026  SL
e10 River Tees – Lower Dinsdale Open      09 Aug 2026  SL
e11 Sessay Alders – Alan Stephens Trophy  23 Aug 2026  AD
e12 Derwent Reservoir – Dave Jobson       06 Sep 2026  SL
e13 Woodlands Yorkshire Cup               20 Sep 2026  AD
e14 Hebron Saturday Open                  04 Oct 2026  SL
e15 Whittledene Match Lake – Tommy        18 Oct 2026  SL
e16 River Tees – Lower Dinsdale Autumn    01 Nov 2026  SL

## If Supabase Pauses Again
1. Go to supabase.com → bwac-league project → Restore project
2. Wait 2-3 minutes
3. Run in SQL Editor to verify RLS policies still active:
   SELECT * FROM pg_policies WHERE tablename = 'kv';
   (should return 2 rows: allow_read and allow_write)
4. If policies missing, re-run:
   ALTER TABLE kv ENABLE ROW LEVEL SECURITY;
   CREATE POLICY "allow_read" ON kv FOR SELECT USING (true);
   CREATE POLICY "allow_write" ON kv FOR ALL USING (true) WITH CHECK (true);
5. Test: curl -s https://bwacstandings.netlify.app/.netlify/functions/data

## If Netlify Usage Resets Needed
netlify deploy --prod from inside bwac-app folder
