# Nurlan Qadirov

**Frontend Developer — React · Next.js · TypeScript**
📍 Istanbul, Türkiye · 🟢 Open to full-time frontend roles (on-site / hybrid in Istanbul, or remote)

I build fast, multilingual, production web apps with React, Next.js, TypeScript and Tailwind CSS — and I take them all the way to a live server. I have shipped sites for real clients end to end: interface, admin panel, authentication, deployment and SEO.

I previously worked as an in-house developer at a cybersecurity company, which shaped how I build: every interface is designed through three lenses at once — user experience, performance and security.

🌐 [nurlanqadirov.az](https://www.nurlanqadirov.az) · 💼 [LinkedIn](https://www.linkedin.com/in/nurlan-qadirov-617470315) · ✉️ info@nurlanqadirov.az
🗣️ Azerbaijani (native) · Turkish · English · Russian

---

## Featured work

Each project has a case study on my site covering the problem, the architecture and the reasoning behind every technical decision — including the trade-offs I chose against.

### Harmal — luxury jewellery e-commerce
[harmal.az](https://harmal.az) · [Case study →](https://www.nurlanqadirov.az/en/projects/harmal)

Trilingual (AZ/EN/RU) e-commerce site for a Baku brand selling handmade jewellery and silk kəlağayı. Built from scratch — not Shopify or WooCommerce.

- Next.js App Router, one route per language, hreflang alternates
- Prisma + SQLite data model
- JWT authentication in an httpOnly cookie
- Custom admin panel: products, collections, journal, image uploads, enquiries
- Self-hosted on a VPS — Nginx reverse proxy, PM2

### Aristocrat Social & Business Club — invitation-only membership platform
[aristocratnetworking.club](https://aristocratnetworking.club) · [Case study →](https://www.nurlanqadirov.az/en/projects/aristocrat)

Membership site for a business club that admits members by invitation only — built with a deliberate constraint: no database.

- Multi-step application flow, events calendar, two membership tracks
- Content stored as JSON files on the server, sized to the real write volume
- JWT authentication in an httpOnly cookie, custom admin panel
- Self-hosted on a VPS — Nginx, PM2

### Uğur Klima Vent — corporate site with content admin
[klimavent.az](https://klimavent.az) · [Code →](https://github.com/NurlanQadirov/ugurklimavent)

Trilingual corporate site for an HVAC company, with an admin panel so the client manages their own content.

- Next.js App Router, i18n routing, Prisma
- Admin panel at `/admin`, environment-based configuration, deploy scripts

### nurlanqadirov.az — portfolio & case-study site
[Live →](https://www.nurlanqadirov.az) · [Code →](https://github.com/NurlanQadirov/portfolio)

- Four languages on separate routes (`/az`, `/en`, `/ru`, `/tr`) with localised slugs and hreflang
- Connected JSON-LD graph (Person, Service, FAQPage, BreadcrumbList…) addressed by `@id`
- Open Graph images generated per case study at request time

---

## Other work

| Project | What it is | Stack |
|---|---|---|
| Telco Group | IT infrastructure & cybersecurity company — live system-status panel, 25+ systems in four solution groups | Next.js, TypeScript, Tailwind |
| Cyber Mine | Cybersecurity & IT consulting firm | React, Vite, Tailwind |
| Aykhan Ashrafov | Cybersecurity engineer portfolio — terminal aesthetic, live log panel, verifiable certifications | React, Vite, Tailwind, Framer Motion |
| Reform / MyData | Digital transformation company — networking, cybersecurity, IT consulting | React, Vite, Tailwind |
| ZM Tech | IT services company — four service tracks in a tabbed panel | React, Vite, Tailwind |
| Dəniz Restaurant | Trilingual QR menu, 14 categories, built for weak restaurant Wi-Fi | React, Vite, Tailwind |
| E-Partners | Business consultancy landing page | HTML, CSS, JavaScript |
| RentCar Baku *(personal project)* | Car rental platform — trilingual routing, filtering by brand/class/budget, WhatsApp booking flow | Next.js, TypeScript, Tailwind |

---

## Stack

**Frontend** — React · Next.js (App Router, Server Components) · TypeScript · Tailwind CSS · Redux · Framer Motion · Vite
**Backend** — Next.js route handlers · Node.js · Prisma · SQLite · REST APIs · JWT auth
**Infrastructure** — VPS · Nginx · PM2 · Vercel · Git
**Also** — technical SEO · structured data (JSON-LD) · Core Web Vitals · i18n architecture · accessibility

---

## How I work

- **Security is a default, not a feature.** Auth tokens live in httpOnly cookies, not localStorage. Auth checks run inside every route handler, not only in middleware — hiding a button is not protection.
- **Clients own their content.** If changing a price needs a developer, the site is stale within months. Projects that need one get a real admin panel.
- **Technology sized to the load.** One project runs on SQLite, another on JSON files — both deliberate, both documented. The discipline is in not adding what isn't needed.
- **Built to be read by machines too.** Structured data on every page, so search engines and AI assistants read facts instead of guessing.

---

💬 Looking for a frontend developer in Istanbul? Reach me at **info@nurlanqadirov.az** or on [LinkedIn](https://www.linkedin.com/in/nurlan-qadirov-617470315).
