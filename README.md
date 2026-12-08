# Road To

**A whole event weekend on one phone page: timeline, maps, packing boxes, guests, vendors and costs.**

**Live demo: https://road-to.pages.dev** (made-up wedding, made-up lodge, dummy data)

## Why

A wedding weekend has a crew: planner, family, vendors. Each needs the same
answers at the same moment, on a phone, without digging through chats and
spreadsheets.

## What it does

- Hour-by-hour timeline and site maps.
- Boxes with photos of what is inside and where it goes.
- Guests, vendors and a costs tab, including promised against received gifts.
- Installs to a phone's home screen.

## How it works

One static `index.html` with its images and web manifest. The costs tab loads
`costs-data.json` when opened. GitHub Actions deploys every push to Cloudflare
Pages. The same page serves as the template for client copies.

## Tools

HTML, CSS, JavaScript, GitHub Actions, Cloudflare Pages.
