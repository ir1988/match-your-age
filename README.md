# Match Your Age

A decade-themed pop-culture quiz that quietly records how people answer — timings,
hesitations, mind-changes and mouse movement — then reveals it all at the end,
along with an operator dashboard showing what a marketer would see across everyone.

## Deploy to Vercel (2 clicks, no terminal)

1. Go to **vercel.com** and sign in.
2. **Add New → Project**.
   - If you uploaded this folder to a GitHub repo: pick **Import** next to that repo.
   - Or drag this whole folder onto the Vercel dashboard ("deploy a folder").
3. Leave every setting as default (it's a static site — no build step, no framework).
4. Click **Deploy**.
5. You get a link like `match-your-age.vercel.app`. **That's the link you send to everyone.**

To use your own name/domain: Project → **Settings → Domains → Add**.

## Where the data goes

Every finished session is written to the **`mya_sessions`** table in your
Supabase project **`real-or-not`**. The in-game dashboard reads straight from it.
No login is required for players — anyone who opens the link can play, and their
session is saved.

- Supabase URL and the public (publishable) key are already embedded in `index.html`.
  The key is meant to be public in client apps; row-level security limits it to
  inserting and reading this one table.
- Because the dashboard reads all rows with that public key, anyone with the link
  can see the aggregate dashboard. If you want the dashboard private, remove the
  SELECT policy on `mya_sessions` in Supabase (keep INSERT) and view the data in
  the Supabase table editor instead.

## Files

- `index.html` — the whole game (one self-contained file).
- `vercel.json` — static-site config.
- `README.md` — this file.
