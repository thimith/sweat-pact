# Sweat Pact

A two-person workout accountability tracker: animated characters, weekly goals, streaks, notes, and a loser's dare deck.

- Static site, no build step. GitHub Pages serves the repo root.
- Data lives in Supabase (tables `sweatpact_pacts` / `sweatpact_docs`), reached only through the `sweatpact_get` / `sweatpact_put` functions.
- Open https://thimith.github.io/sweat-pact/ — no invite link needed. Note: anyone with the address can view and log.
