# Flow+ Jamaica Campaign Studio

A team campaign workspace backed by Supabase Auth, Postgres, and Realtime. The original Calendar, Swimlane, Sheet, campaign brief, holiday markers, and 40-campaign Jamaica plan are included. HTML, CSS, and JavaScript are separate files. The `site` folder runs as-is on a static host.

## Update your existing Netlify site

1. Unzip the download.
2. Open `site/js/config.js` to confirm the project URL and publishable key. This bundle already includes the public values you supplied. If you change projects, replace both values with the ones from **Connect** in the new Supabase project.
3. Keep the existing Supabase schema and test user. The old app tried to sort `campaign_seed` by an `id` column. The new app uses the existing `singleton` column. No SQL change is required to fix this error.
4. In your existing Netlify project, open **Deploys** and drop the **site** folder into the manual deploy area. For a new Netlify site, drop the same folder into [Netlify Drop](https://app.netlify.com/drop). The folder you deploy should contain `index.html`, `css`, and `js` at its top level.
5. Open the deployment URL and sign in with the email and password you created for **Flow Campaign** in Supabase. If the previous deployment is still visible, reload the page after the new deploy is published.

## Load your original campaign calendar

1. In Supabase, go to **Table Editor → profiles**. Find your profile using the UID shown under **Authentication → Users**. Set `name` to your display name and `role` to `admin`.
2. Sign out and sign in again. If the database is empty, click **Seed from sample plan**. All 40 original campaigns load into **November 2026**. Use **Jump to month** if you switched months. Seeding is available once and requires an empty calendar. Existing campaigns are preserved.
3. Select **+ New campaign** to open the full editor. Choose date, KPI, format, app, audience, status, and owner. Add the campaign name, customer-facing title and body, CTA, creative, and notes. Preview the placement and click **Create campaign**. To update an existing campaign, open it and click **Edit campaign**. You can also duplicate it, tick it complete, edit via Sheet, or drag it to a new day.

## Start with a new Supabase project

1. Create a dedicated Supabase project.
2. Paste `supabase/schema.sql` into **SQL Editor → New query** and run it once.
3. Under **Authentication → Sign In / Providers**, keep Email enabled and turn off public sign-ups. Under **Authentication → Users**, create each team member with email, password, and **Auto Confirm User**. Profiles are created automatically.
4. Promote an admin in **Table Editor → profiles**. Confirm Realtime is enabled in the project.
5. Update `site/js/config.js` and deploy the `site` folder. Use the browser-safe publishable or legacy anon key.

## Test the team workflow

- Open the same deployment in two different browser profiles, one as admin and one as editor. Change a campaign title or date in one window and check the second. Confirm both names show in the online avatars.
- Try **Upload CSV** with the bundled `sample_campaigns.csv`. It contains all three formats on 27 November 2026. The downloadable in-app template omits dates so the shared date picker can be tested.
- Mark a campaign complete, then uncheck it to restore its previous status. Use **Activity** to review edits and imports. Admins can undo an entire CSV import.
- Try going offline with the calendar already open. Pending edits are stored in that browser and retry when it reconnects. Rejected edits stay pending until retried or discarded.

For local testing, run `python3 -m http.server 8080` from inside `site`, then open [http://localhost:8080](http://localhost:8080). Authentication uses the configured Supabase project in local and hosted builds.

## Files

- `site/index.html` — Workspace markup and script load order
- `site/css/` — Original calendar styles, team controls, and workspace styles
- `site/js/config.js` — Public Supabase project values
- `site/js/sample-plan.js` — The original 40 campaigns
- `site/js/` — Views, editor, CSV import, drag-and-drop, and Supabase sync
- `supabase/schema.sql` — Fresh-project schema
- `sample_campaigns.csv` — Three-format import example
# Flow-Campaign-Studio
