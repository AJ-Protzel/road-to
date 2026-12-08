# Road To

**A whole event weekend on one phone page: timeline, maps, packing boxes, guests, vendors and costs.**

**Live demo: https://road-to.pages.dev** (live; made-up wedding, made-up lodge, dummy data)

## Why

A wedding weekend has a crew: planner, family, vendors. Each needs the same
answers at the same moment, on a phone, without digging through chats and
spreadsheets. "Where does box 7 go?", "Where is the groom at 4pm?", "When does
the photographer arrive?" should each be one tap away.

## Used for real

The private original ran a real wedding weekend in November 2026 and went to
the day-of coordinator. The boxes were packed and labeled to match the page.
This repo is the public copy with every name, place and number replaced.

## What it does

- **Timeline:** Friday, Saturday and Sunday tabs, hour by hour, with a column
  per key person and the box each task needs.
- **Maps:** site, ceremony seating, reception seating and setup layout.
- **Boxes:** each packing box with photos of what is inside, where it goes and
  setup steps. Crew tick items off as they unpack; progress saves on the phone
  and has a reset.
- **Guests:** parties, where each person sleeps, their role in the day, and the
  plate count.
- **Vendors:** contacts, arrival and leave times, and notes.
- **Costs:** paid, due and committed, payment plans split into parts, and gifts
  promised against gifts received.
- Installs to a phone's home screen and prints cleanly.

## How it works

- One static `index.html` (about 150 KB), 41 WebP photos (about 430 KB in all)
  and a web manifest. No framework and no build step, so it loads fast on
  venue Wi-Fi.
- Tabs are sections with ARIA tab roles, so a screen reader can use them.
- The costs tab fetches `costs-data.json` only when opened. In the original
  that file came from a Postgres function in Supabase that totaled every
  payment, part payment and gift; the books were frozen into the file when the
  event closed.
- The original is locked to one owner login by a Cloudflare Pages middleware
  function. This demo has no login because its data is fake.
- GitHub Actions deploys every push to `main` to Cloudflare Pages, publishing
  only the site files.

## Decisions

- **Static page over an app.** The crew needed to read, not edit. One file
  with no backend cannot go down mid-event, and any phone opens it.
- **Photos over lists.** "Amber vases, box 7" means little to a helper who did
  not pack it; a photo of the open box does.
- **Freeze the data when the event ends.** Once the money stopped moving, the
  database link was removed and the numbers kept as a file, so the page keeps
  working with nothing to maintain.

## Tools

HTML, CSS, JavaScript, WebP, GitHub Actions, Cloudflare Pages (Supabase,
Postgres and Pages Functions in the private original).
