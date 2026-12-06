# Thilak — The Series

A streaming-inspired portfolio for Thilak Govind S S, adapted from [Portfolio_series](https://github.com/Sushmitadasari/Portfolio_series). The site uses React, Vite, Tailwind CSS and Framer Motion. Portfolio content lives in `src/data/portfolio-data.json`; supplied photographs, certificates and presentation files live under `public/assets`.

## Featured project: Best Kirana Stores

**Personal Admin OS for Kirana Stores** · Team Quantum Forge · HackSprint 2026, MAHE Bengaluru · Top 12 finalist

A Tamil/English voice-first money planner for small grocers. It turns speech and supplier-bill photos into reviewable entries, calculates a weekly cash forecast from store records, and flags collections and upcoming bills. The owner confirms before entries are saved or reminders are sent.

[Official HackSprint project](https://www.commudle.com/builds/personal-admin-os-kirana-store) · [Project site](https://hacksprint-jet.vercel.app/) · [Demo video](https://hacksprint-jet.vercel.app/video/demo.mp4) · [My fork](https://github.com/Thilakgovind/best-kirana-stores) · [Original team repository](https://github.com/ShaanGS/hacksprint)

<p>
  <img src="https://raw.githubusercontent.com/ShaanGS/hacksprint/09e2bec0b014053b7713e77e8b8c4d007d966478/docs/screens/home.png" alt="Weekly cash forecast with labelled demo data" width="210">
  <img src="https://raw.githubusercontent.com/ShaanGS/hacksprint/09e2bec0b014053b7713e77e8b8c4d007d966478/docs/screens/stock.png" alt="Stock and supplier bill capture with seeded demo data" width="210">
</p>

Screenshots show seeded demo data. Project and screenshots credited to Team Quantum Forge; see the [upstream MIT license](https://github.com/ShaanGS/hacksprint/blob/09e2bec0b014053b7713e77e8b8c4d007d966478/LICENSE).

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
