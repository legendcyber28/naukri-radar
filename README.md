# Naukri Radar

Sarkari exam calendar with an eligibility check, in Hindi and English.

**Live:** https://naukri-radar.vercel.app/

![Naukri Radar](screenshot.png)

## What it does

- Upcoming government exams with the last date, posts, fee and qualification
- Filters by board (SSC, UPSC, banking, railways, defence, state) and by stage
- Eligibility check: put in your age, category, gender, PwBD status and qualification, and it tells you which forms you can actually fill
- Per-exam timeline, fee table, last cutoff and your own note
- Hindi and English, switchable

## Run

Open `index.html` in a browser. Nothing to install.

## Deploy

It is a static folder, so any static host works. On Vercel:

```
vercel --prod
```

## Data

- Data is in `localStorage` on the device. Exam dates come from official notices; check the notice before you pay a fee.

## Keys

- No keys, no accounts.

## License

No license file is included yet. Ask the owner before you redistribute it.
