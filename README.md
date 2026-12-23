# The Laundry Verdict

![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/laundry-verdict/
**Repo:** https://github.com/thebullbrew/laundry-verdict

## What it does

A laundry judge for landlords and small multifamily investors. It prices three roads side by side over your hold — no laundry at all, in-unit machines in every unit, or one common coin/card room — and renders a wax-seal verdict: INSTALL IN-UNIT, GO COMMON ROOM, CLOSE CALL, or SKIP THE LAUNDRY.

Each road is priced honestly: premium rent tenants will actually pay, coin/card revenue, vacancy saved from faster fills (turnovers × days faster × daily rent), landlord-paid utilities, maintenance, and a replacement reserve of 70% of install cost spread over machine life — because machines die, and a verdict that forgets that is a sales pitch.

It also solves the break-even in-unit premium (the smallest premium whose NPV clears $0), shows payback for both paid roads, runs a $0–$150/mo premium sensitivity table, ships 4 presets (Small Duplex, Student 6-Plex, Garden 12-Unit, No Hookups — Full Rewire), and saves cases locally with a copyable summary.

## The method

Annual net benefit = premium rent + coin revenue + vacancy saved − utilities − maintenance − replacement reserve. NPV discounts that stream over the hold at your rate, minus the full upfront install. Doing nothing is the $0 baseline — and it wins more often than equipment salesmen admit.

## Run it

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Works offline as a PWA. No backend, no accounts, no data leaves the device.

Dark aesthetic: Variation 8 — Gilded Age.
