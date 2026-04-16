# Portfolio Website Roadmap (Alisha Gehlot)

This roadmap is based on your resume reference and your requirements:
- Orange & white color scheme
- Tailwind CSS
- Mobile responsive
- Enlarged profile picture in the hero
- “Slides” navigation: pages move left → right (animated transitions)
- Automated deployment via GitHub + Vercel

> Note: This repo currently contains **no implementation yet**. This file is a plan only.

---

## 1) Content & Information Architecture (from resume)

- **Home/Hero**
  - Name, location, email, LinkedIn
  - Enlarged profile photo
  - CTA: Projects, Resume download
- **Summary / About**
- **Skills**
  - Python, C/C++, JavaScript, HTML/CSS, Django, React, REST API, Postman
- **Projects**
  - Clarity Clock (AI task management; Tailwind UI; Firebase auth/DB)
  - Abrina (Poison detection; NLP + preprocessing; real-time alerts)
- **Experience**
  - IBM PBEL Cloud Computing Internship (Virtual, Jan 2026–Present)
- **Education**
  - B.Tech IT (CMC), SVVV (2022–Present)
  - Higher Secondary (2022), Secondary (2020)
- **Certifications**
  - AWS Cloud Foundation, Cloud App Dev, Microservices, Python Dev, etc.
- **Languages**
  - English, Hindi
- **Soft Skills**
  - Communication, Teamwork, Quick learning, Attention to detail, Time management, Task prioritization
- **Contact**
  - Email + LinkedIn, optional form

---

## 2) UX/UI Requirements (design spec)

- **Theme**
  - Background: white
  - Surfaces/cards: soft orange tint (example: `orange-50`)
  - Borders: `orange-200`
  - Accent: `orange-500` / `orange-600`
- **Cards**
  - Rounded corners (`rounded-2xl`)
  - Soft shadow
  - Clear hierarchy: title → bullets → tags
- **Mobile responsiveness**
  - Mobile-first layout
  - Stacked sections; nav becomes compact (hamburger or bottom nav)
  - Project cards become 1-column; timeline vertical
- **Slide transitions**
  - On navigation, new page slides **in from right**, old page slides **out to left**
  - Duration 250–450ms
  - Easing: ease-out in, ease-in out

---

## 3) Tech Plan (recommended)

Choose one:

### Option A: Next.js + Tailwind (recommended for Vercel)
- Great defaults for routing, SEO, performance
- Easy deployment on Vercel
- Built-in image optimization

### Option B: Vite + React + Tailwind
- Lightweight SPA
- Slide transitions are straightforward with a router + animation library

---

## 4) Implementation Phases (checklist)

### Phase 0 — Repo setup
- Initialize repo
- Add `.gitignore`
- Add `README.md`
- Add Tailwind setup

### Phase 1 — UI skeleton (no content polish yet)
- Layout shell: header/nav + main + footer
- Routes/sections: Home, About, Skills, Projects, Experience, Education, Certifications, Contact
- “Card” component style in the target shade

### Phase 2 — Content integration (from resume)
- Fill each section with resume content
- Add “Project detail” sections/pages (optional)

### Phase 3 — Interactions
- Slide transitions left→right between pages
- Smooth scroll / active nav highlighting (optional)

### Phase 4 — Mobile polish
- Responsive typography
- Touch-friendly buttons
- Optimize spacing and card stacking

### Phase 5 — Deployment automation
- GitHub repo created
- Vercel project connected to GitHub
- Automatic deploy:
  - **Preview deployments** on PRs
  - **Production deployment** on merge to `main`

### Phase 6 — Testing
- Manual test checklist (see below)
- Lighthouse/Performance pass (optional)

---

## 5) Commands (later, when implementation starts)

These are placeholders so you can use voice commands quickly later.

- **Install deps**: `npm i`
- **Run dev**: `npm run dev`
- **Build**: `npm run build`
- **Preview**: `npm run preview` (Vite) / `npm run start` (Next)

---

## 6) Deployment (GitHub → Vercel)

High-level flow:
- Push to GitHub
- In Vercel: “New Project” → import the GitHub repo
- Vercel auto-detects framework, runs build, deploys

Recommended Vercel settings:
- Production branch: `main`
- Enable preview deploys

---

## 7) Test Plan (manual)

- **Responsiveness**
  - iPhone SE / 12 / 14 Pro Max sizes
  - Android mid-size
  - Tablet breakpoint
- **Hero**
  - Profile photo is visibly large and crisp
  - CTA buttons visible without scrolling
- **Projects**
  - Cards align, wrap correctly, and remain readable
- **Transitions**
  - Navigation triggers slide animations correctly
  - No jank on mid-range devices
- **Links**
  - Email opens mail client
  - LinkedIn opens correct profile
- **Accessibility basics**
  - Contrast ok
  - Focus ring visible
  - Keyboard navigation works

---

## Files created in this folder

- `flowchart.html` (flowchart + spec)
- `ROADMAP.md` (this roadmap)
- `ROADMAP.doc` (Word-openable version)

