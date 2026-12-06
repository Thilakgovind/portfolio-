# Thilak Govind | Project Showcase

Selected builds in applied AI, embedded systems and web development. Open a checked demo first, then follow the code and screenshots.

## Try these demos

### TenderKavach / Namma Tender
A bid-readiness assistant that compares tender requirements with supplier evidence, flags missing or expired documents, and directs uncertain findings to human review.

[Open sample demo](https://namma-tender-rescue.vercel.app/) · [Source code](https://github.com/Thilakgovind/tenderkavach-bid-rescue)

Choose **Check my bid → Sample Mode → Open Sample Mode Workspace**. Verified: the sample findings view displayed passes, blockers and review cases with document evidence. Live upload requires sign-in and was not tested.

<img src="https://raw.githubusercontent.com/Thilakgovind/tenderkavach-bid-rescue/9a18f2464cc2310515c85c826a407a6593fc7d46/docs/video/Findings-1440.png" alt="TenderKavach sample findings with pass and blocker evidence" width="700">

### ProjectMatch
An organizer dashboard that separates claimed skills from demonstrated skills and explains why people were selected for a team.

[Open ProjectMatch](https://projectmatch-wine.vercel.app/) · [Source code](https://github.com/Thilakgovind/projectmatch)

Click **Live Demo** to open the seeded Smart Healthcare Monitoring team. Verified: the four-person roster, Growth Pick and evidence scores loaded.

<img src="docs/showcase/projectmatch.jpg" alt="ProjectMatch sample organizer dashboard with evidence scores" width="330">

### Medusa JF-4 / Smith Chart Lab
An interactive RF matching lab with a guided shunt-stub example, a Smith chart and an animated probe.

[Open Smith Chart Lab](https://lakshmi-bomb.vercel.app/) · [Source code](https://github.com/Thilakgovind/lakshmi-bomb)

Click **Run live probe** and watch the probe distance change. That interaction was verified; the optional local AI tutor was not tested on the public site.

<img src="docs/showcase/medusa.jpg" alt="Medusa Smith chart showing the load and impedance matching path" width="380">

## Other public builds

| Project | Access | What was checked |
| --- | --- | --- |
| [StudySpot SRM](https://studyspot-srm.web.app/) · [Code](https://github.com/Thilakgovind/library-design-thinking) | Google sign-in | The sign-in screen loads. Reservations and availability were not tested with an account. |
| [Mental Wealth](https://mental-heath-app.vercel.app/) · [Code](https://github.com/Thilakgovind/mental-Heath-app) | Public prototype | The prototype page responds; this is a reflection tool, not a clinical product. |

## Hackathon case study: Best Kirana Stores

**Personal Admin OS for Kirana Stores** · Team Quantum Forge · Top 12, HackSprint 2026 at MAHE Bengaluru.

The prototype turns Tamil/English voice and supplier-bill photos into entries that a shopkeeper can review. It forecasts a cash shortfall using shop records and prompts the owner before saving entries or sending reminders.

[Watch the recorded demo](https://hacksprint-jet.vercel.app/video/demo.mp4) · [Official project submission](https://www.commudle.com/builds/personal-admin-os-kirana-store) · [Thilak’s fork and full gallery](https://github.com/Thilakgovind/best-kirana-stores) · [Original team repo](https://github.com/ShaanGS/hacksprint)

<p>
  <img src="https://raw.githubusercontent.com/ShaanGS/hacksprint/09e2bec0b014053b7713e77e8b8c4d007d966478/docs/screens/home.png" alt="Kirana Stores weekly cash forecast using demo data" width="205">
  <img src="https://raw.githubusercontent.com/ShaanGS/hacksprint/09e2bec0b014053b7713e77e8b8c4d007d966478/docs/screens/stock.png" alt="Kirana Stores stock and supplier bill capture using demo data" width="205">
</p>

These are original team screenshots with seeded data. The hosted interactive demo did not pass the availability check, so the recording is the demo link above.

## GitHub cleanup

**December 6, 2026:** Audited 35 repositories and cross-checked 19 Vercel projects. Moved eight redundant, placeholder or practice repos out of active use. Five unlinked README-only placeholders were subsequently deleted; three repos remain archived.

- The showcase points to one preferred link per project. Duplicate code with separately reachable public deployments was kept to avoid breaking those links.
- Projects with a broken or unverified deploy are not advertised as working demos. Unique code and local-only projects remain available.
- A page loading is not the same as an application workflow passing. Each featured project says what was tested.

## About this portfolio repository

This is the React, Vite, Tailwind CSS and Framer Motion portfolio, adapted from [Portfolio_series](https://github.com/Sushmitadasari/Portfolio_series). Its project content lives in `src/data/portfolio-data.json`.

## Run locally

```sh
npm ci
npm run dev
```

## Build for deployment

```sh
npm run build
```

Deploy the generated `dist` directory as a static site. No server environment variables are required. The public resume copy has its phone number removed, and the JSON does not include the private number.
