# Road To

A public demo of the event crew sheet: timeline, maps, boxes, guests, vendors and costs for a made-up weekend wedding at a made-up lodge.
Live at https://road-to.pages.dev. Every name, number, phone, email and photo here is dummy data.

This repo is the demo, the place to try new features and fix bugs, and the template that client copies are made from.

- `index.html` is the whole sheet; the images, icons and `manifest.webmanifest` sit beside it. The page text is inline in it.
- `costs-data.json` is the Costs tab's data, fetched when the tab opens. `money_promised` fills the Promises list; `promised_by` names the giver whose received gifts come off it.
- Images are drawn placeholders standing in for photos and maps.
- No sign-in: the site is fully public and static.
- Deploy: every push to `main` runs `.github/workflows/deploy.yml`, which needs the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. It publishes everything except `README.md` and dot files. By hand: `gh workflow run deploy.yml`.
