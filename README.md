# InCampus — Sustainable Campus Super-App

> **One Campus. Smarter Resources. Greener Students.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-166534?style=for-the-badge&logo=vercel&logoColor=white)](https://hackaton-12-18-2026.vercel.app/)
[![React](https://img.shields.io/badge/React-18.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge)](./LICENSE)

**Live Deployment:** [https://hackaton-12-18-2026.vercel.app/](https://hackaton-12-18-2026.vercel.app/)

---

**InCampus** (`incampus-gp`) is a mobile-first, bilingual (**TR / ENG**) web prototype built in **5 hours** by **Yiğit Alpaslan**, **Hamide Eylül Miçooğulları**, and **İsmail Ege Efendioğlu** for the **CIU Inter-University Hackathon 2026 (Hack the Campus)** that simplifies everyday university life while lowering the environmental footprint of campus operations.

## Why InCampus?

Campus sustainability efforts often fail because they operate in silos and rely on guilt rather than convenience. Students waste time searching for library desks or affordable meals between classes, under-occupied library floors consume HVAC and lighting energy unnecessarily, cafeteria surplus goes to waste, and study materials or dorm gear are bought new every semester.

**InCampus** unites three core sustainability pillars—**Smart Campus Reservations & Energy Consolidation**, **Circular Peer Sharing**, and **Zero-Waste Campus Food**—together with a preset **Campus Quick Assistant**, all connected by a single **Green Point (GP)** reward economy. Instead of blocking access or relying on rigid penalties, the app saves students time and money every day while rewarding eco-friendly actions with tangible campus perks.

---

## App Screenshots

<div align="center">

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="docs/screenshots/01-login.png" alt="InCampus Sign-In and Demo Profiles" width="195" /><br />
      <sub><b>1. Sign-In &amp; Demo Profiles</b><br />Quick Low/High GP demo login &amp; ENG/TR toggle</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/screenshots/02-home-reservations.png" alt="Quick Guide and Active QR Pass" width="195" /><br />
      <sub><b>2. Quick Guide &amp; QR Pass</b><br />3-step onboarding &amp; active QR check-in/out</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/screenshots/03-library-floors-booking.png" alt="Smart Reservation and Library Floors" width="195" /><br />
      <sub><b>3. Smart Booking &amp; Floors</b><br />Facility booking &amp; 85% floor consolidation lock</sub>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/screenshots/07-campus-food.png" alt="Zero-Waste Campus Food and GP Perks" width="195" /><br />
      <sub><b>4. Zero-Waste Campus Food</b><br />Rescued meals, 80% portions &amp; GP perks</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/04-circular-share.png" alt="Circular Share with AI Note Matching" width="195" /><br />
      <sub><b>5. Circular Share</b><br />AI-matched course notes, devices &amp; furniture</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/05-connect-owner.png" alt="Connect with Owner Handover Modal" width="195" /><br />
      <sub><b>6. Peer Handover</b><br />Direct owner messaging for quick campus pickup</sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="docs/screenshots/06-campus-qa.png" alt="InCampus Quick Assistant Q&amp;A" width="195" /><br />
      <sub><b>7. Campus Quick Assistant</b><br />Instant preset Q&amp;A for exams, permits &amp; rules</sub>
    </td>
  </tr>
</table>

</div>

---

## Core Modules & Features

All modules live inside a responsive mobile-first shell (`src/App.tsx`) with live **Turkish (`TR`, default) / English (`ENG`)** language switching, persistent GP header, toast feedback, and a collapsible 3-step **Quick Guide**.

### 1. Dual Demo Sign-In & Onboarding
* **One-Click Demo Profiles (Ali Yilmaz):**
  * **Sign in as a Low GP (`65 GP` — Eco Starter):** Experience earning GP from scratch via QR check-outs, study notes, peer borrowing, and zero-waste meals.
  * **Sign in as a High GP (`520 GP` — Campus Guardian):** Immediately redeem `500 GP` for the **50% Coffee Discount (`GREEN50`)** voucher and compare profile-specific AI study note match scores.
* **Quick Guide ("How InCampus Works"):** Expandable 3-card onboarding summary (`1. Reserve & QR`, `2. Share & Connect`, `3. Zero-Waste Food`) at the top of the dashboard.

### 2. Smart Reservations & Library Energy Consolidation (`Reserve` Tab)
* **Active Reservations & Two-Step QR Pass:** Pre-seeded with an active reservation (`RES-842` · `Library · STD-01`). Opening any active pass displays a simulated QR code modal with **Simulate QR Check-In** and **QR Check-Out (`+15 GP`)**—releasing library desks cleanly back to `OFF` upon check-out.
* **Multi-Facility Booking Form:** Reserve **Library desks** (`PC` / `Std`, `Solo` / `Grp`, `Quiet` / `Norm`) or outdoor **Basketball** and **Tennis** courts (`0W HVAC`) by date (`Today` / `Tomorrow`), start time (`12:00`–`20:00`), and duration (`1 Hour`, `3 Hours`, or `3+ Hours`).
* **Real-Time Energy Estimate (`Est. kWh`):** Computes estimated electricity consumption for the selected facility, desk type, study mode, and duration (`35 W` Standard Solo, `140 W` PC Solo, `180 W` Standard Group, `260 W` PC Group, `0 W` outdoor courts).
* **85% Floor Consolidation Lock (`Simulated Estimate`):** Visualizes **15 simulated desks** across **3 floors**:
  * **Floor 1 (12 desks):** `PC-01`–`PC-03`, `STD-01`–`STD-07`, `GRP-01`–`GRP-02` (starts at `75%` occupancy: `8 IN`, `1 RES`, `3 OFF`). Tap any available (`OFF` / white) desk directly on the grid to pre-select it.
  * **Floor 2 — Micro-Zone 2A (3 desks):** `2A-01`, `2A-02` (`35 W` Standard), `2A-03` (`140 W` PC) remain locked until Floor 1 reaches `≥ 85%` occupancy.
  * **Floor 3:** Remains locked in energy-saver mode.
  * **Live Demo Toggle:** Flip **Simulate Floor 1 at 86% (Unlock 2A)** to dynamically unlock Floor 2 Micro-Zone 2A on demand.

### 3. Circular Campus Share (`Share` Tab)
* **Category Filtering:** Filter across **All**, **Study Notes (AI)**, **Device**, and **Furniture** (6 pre-seeded campus items).
* **AI-Matched Digital Study Notes (`+20 GP`):** Course notes (`CS 101`, `MATH 204`) display profile-aware AI match scores (`88%` / `76%` for Low GP; `64%` / `91%` for High GP) with contextual recommendation banners and one-tap **Open Note** digital PDF access (zero paper waste).
* **Urgent Device Micro-Borrowing (`+15 GP`) & Dorm Furniture Transfer (`+30 GP`):** Covers campus essentials (*Casio fx-991EX Scientific Calculator*, *USB-C to HDMI Adapter & 65W Charger*) and dorm reuse (*Ergonomic Study Chair & Foldable Desk*, *LED Desk Lamp & Wooden Bookshelf Organizer*).
* **Direct Peer Handover Modal:** Clicking **Connect with Owner** opens a modal with owner handle, campus pickup point, and one-tap preset handover messages that instantly credit the item's GP reward.

### 4. Zero-Waste Campus Food & GP Perks (`Food` Tab)
* **500 GP Coffee Discount Perk:** Redeem `500 GP` to activate a **50% Discount on Any Campus Coffee** voucher (`Code: GREEN50`) for Library Café; students below `500 GP` see the exact remaining GP needed.
* **Daily Zero-Waste Meal Menu:**
  * **Rescued Daily Tray (Soup + Main + Ayran)** — Main Cafeteria · `65 TL` · Ready now (`0 min queue`) · `+15 GP` (*Zero-Waste Pick*)
  * **Smart 80% Portion Veggie & Chicken Bowl** — Engineering Canteen · `85 TL` · `6 min prep` · `+15 GP` (*80% Smart Portion*)
  * **Rescued Whole-Grain Sandwich & Filter Coffee** — Library Café · `55 TL` · `3 min pickup` · `+10 GP` (*Express Break*)

### 5. Preset-Only Campus Quick Assistant (`Campus Q&A`)
* Floating bottom-right assistant drawer with **zero free-text input**—students tap bilingual preset FAQ chips for instant guidance on:
  * **Final Exam Dates** & 24/7 finals-week Library Floors 1–2 hours
  * **Student Residence Permit (*Muhacerat*)** registration steps
  * **Green Points (GP) & QR Check-in/out** rules
  * **Library Floors & Smart Energy** consolidation rules

---

## Green Point (GP) Economy

GP balance is tracked live in the persistent header and unlocks status tiers without ever blocking core campus services. Each share item or food option can be claimed once per session (`claimedIds` guard), and the coffee voucher can be redeemed once while active.

| Tier | GP Threshold | Highlighted Benefits |
| :--- | :--- | :--- |
| **Eco Starter** | `< 100 GP` | Full access to Reservations, Circular Share & Zero-Waste Food (`Low GP` demo starts at `65 GP`) |
| **Green Builder** | `100 – 299 GP` | Green Builder tier status & cafeteria discount eligibility |
| **Campus Guardian** | `300+ GP` | Top sustainability tier (`High GP` demo starts at `520 GP` — ready to redeem `500 GP` for `50%` off coffee via `GREEN50`) |

### GP Actions Overview

| Action | GP Change | Module |
| :--- | :---: | :--- |
| Complete **QR Check-Out** (Library / Court) | `+15 GP` | Reserve |
| Open **Digital Study Note** (AI-matched PDF) | `+20 GP` | Share |
| Connect for **Device Micro-Borrowing** | `+15 GP` | Share |
| Connect for **Dorm Furniture Transfer** | `+30 GP` | Share |
| Reserve **Rescued Daily Tray** or **80% Smart Portion Bowl** | `+15 GP` | Food |
| Reserve **Rescued Sandwich & Filter Coffee** | `+10 GP` | Food |
| Redeem **50% Campus Coffee Discount (`GREEN50`)** | `-500 GP` | Food |

---

## Getting Started (Run Locally)

### Prerequisites
* **Node.js 18+** and **npm** installed on your machine.

### Installation & Development Server

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yigitalpaslan/hackathon_12-18-2026.git
   cd hackathon_12-18-2026
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the local Vite development server:**
   ```bash
   npm run dev
   ```

4. **Open in your browser:**
   Visit the URL printed in your terminal (default: [http://localhost:5173](http://localhost:5173)).

### Available npm Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite 6 development server with HMR |
| `npm run build` | Builds the optimized production bundle into `dist/` |
| `npm run preview` | Serves the production `dist/` build locally for verification |

---

## Interactive 2-Minute Demo Script

Once running locally (or on the [live Vercel deployment](https://hackaton-12-18-2026.vercel.app/)):

1. **Sign In & Language Toggle:** Toggle `TR / ENG` in the top-right corner, then click **Sign in as a High GP (`520 GP`)** (or **Low GP (`65 GP`)** to test earning points first).
2. **QR Check-In / Check-Out:** In **My Reservations & QR Pass**, tap **QR In** on `RES-842` → click **Simulate QR Check-In** → click **QR Check-Out (+15 GP)** to release `STD-01` and watch your GP balance increment live.
3. **Smart Booking & 85% Floor Lock:** Under **New Reservation**, pick **Library** (or **Basketball / Tennis**), choose `1h / 3h / 3+h`, tap any white (`OFF`) desk on Floor 1, and confirm to receive a new QR pass. Then toggle **Simulate Floor 1 at 86% (Unlock 2A)** to unlock Floor 2 Micro-Zone `2A`.
4. **Circular Share & Peer Handover:** Open the **Share** tab, filter by **Study Notes (AI)** to open an AI-matched PDF (`+20 GP`), then tap **Connect with Owner** on a **Device** or **Furniture** listing and send a one-tap pickup message (`+15` / `+30 GP`).
5. **Zero-Waste Food & Coffee Perk:** Open the **Food** tab, reserve any rescued or 80% portion meal (`+10` / `+15 GP`), and redeem **500 GP** for the **50% Coffee Discount (`GREEN50`)** voucher.
6. **Campus Quick Assistant:** Tap the floating **Campus Q&A** button in the bottom-right corner to test instant bilingual preset FAQs.

---

## Tech Stack & Project Structure

* **Frontend:** React `18.3`, TypeScript `5.6` (`strict` mode), Vite `6.0`
* **Styling & Icons:** Tailwind CSS `3.4`, PostCSS / Autoprefixer, Lucide React `0.468`
* **State Management:** Client-side React `useState` hooks inside `src/App.tsx` (in-memory demo state; resets on page refresh or logout)

```text
hackathon_12-18-2026/
├── docs/
│   └── screenshots/          # Mobile UI screenshots displayed in this README
├── src/
│   ├── App.tsx               # Complete prototype: auth profiles, Reserve, Share, Food, modals & Q&A bot
│   ├── main.tsx              # React 18 root mount
│   └── index.css             # Tailwind directives & base theme styling
├── index.html                # HTML entry shell & viewport setup
├── package.json              # Scripts & dependencies (incampus-gp v2.0.0)
├── tsconfig.json             # TypeScript strict configuration
├── vite.config.ts            # Vite 6 + React plugin configuration
├── tailwind.config.js        # Tailwind CSS configuration
├── postcss.config.js         # PostCSS + Autoprefixer configuration
├── LICENSE                   # MIT License
├── README.md                 # Project documentation
└── README.txt                # Quick VS Code setup notes
```

---

## Simulation Assumptions & Known Limitations

All occupancy levels, QR scans, AI note match percentages, owner messages, and cafeteria meal reservations are **simulated client-side** in browser memory (no backend API, database, or physical IoT hardware integration):

* **Estimated Energy Formula:** `kWh = (Watts × Hours) / 1000`, modeled with Standard Solo (`35 W`), PC Solo (`140 W`), Standard Group (`180 W`), PC Group (`260 W`), and Outdoor Sports Courts (`0 W` HVAC). Selecting `3+ Hours` estimates `4h`.
* **Session Persistence:** Prototype state is held in React memory (`useState`) and resets on refresh or logout so demo reviewers can easily replay flows cleanly.
* **Production Readiness Note:** Moving from hackathon prototype to live campus production requires institutional `.edu` SSO authentication, persistent backend storage for reservations and an auditable GP ledger, smart-plug / HVAC relay integration for library floor consolidation, and physical QR verification terminals.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
