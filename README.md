# Nurlan Qadirov

**Frontend & Full-Stack Developer — Baku, Azerbaijan**

I build production web applications and e-commerce platforms with React, Next.js, TypeScript, Tailwind CSS and Node.js. I work day-to-day inside a cybersecurity company, so I approach every interface through three lenses at once: user experience, performance and security.

🌐 **[nurlanqadirov.az](https://www.nurlanqadirov.az)** · 📍 Baku, Azerbaijan · 🗣️ Azerbaijani, English, Russian

---

## Featured work

Every project below has a detailed case study explaining the problem, what was built, and the reasoning behind each technical decision — including the trade-offs I chose against.

### Harmal — luxury jewellery e-commerce
[harmal.az](https://harmal.az) · [Case study →](https://www.nurlanqadirov.az/en/projects/harmal)

A trilingual (AZ/EN/RU) e-commerce site for a Baku brand selling handmade jewellery and natural silk kəlağayı. **Full-stack**, built from scratch — not on Shopify or WooCommerce.

- Next.js App Router, three languages on separate routes with hreflang
- Prisma + SQLite data model
- Hand-rolled JWT authentication stored in an `httpOnly` cookie
- Custom admin panel: products, collections, journal articles, image uploads, enquiries
- Self-hosted on a VPS — Nginx reverse proxy, Next.js server process under PM2

### Aristocrat Social & Business Club — invitation-only B2B membership platform
[aristocratnetworking.club](https://aristocratnetworking.club) · [Case study →](https://www.nurlanqadirov.az/en/projects/aristocrat)

A membership site for a Baku business club that admits members by invitation only. **Full-stack**, with a deliberate architectural constraint: no database.

- Multi-step application flow, events calendar, two membership tracks
- Content and applications stored as JSON files on the server — a decision sized to the write volume, documented in the case study
- Hand-rolled JWT authentication in an `httpOnly` cookie
- Custom admin panel: events, news, image uploads, membership applications
- Self-hosted on a VPS — Nginx, PM2

### Other production sites

| Project | What it is | Stack |
|---|---|---|
| [Telco Group](https://www.nurlanqadirov.az/en/projects/telco-group) | IT infrastructure, cybersecurity and cloud company — live system-status panel, 25+ systems in four solution groups | Next.js, TypeScript, Tailwind |
| [RentCar Baku](https://www.nurlanqadirov.az/en/projects/rentcar-baku) | Luxury car rental platform — trilingual routing, filtering by brand/class/budget, WhatsApp booking flow | Next.js, TypeScript, Tailwind |
| [Cyber Mine](https://www.nurlanqadirov.az/en/projects/cyber-mine) | Cybersecurity and IT consulting firm | React, Vite, Tailwind |
| [Aykhan Ashrafov](https://www.nurlanqadirov.az/en/projects/aykhan-ashrafov) | Cybersecurity engineer portfolio — terminal aesthetics, live log panel, verifiable certifications | React, Vite, Tailwind, Framer Motion |
| [Reform / MyData](https://www.nurlanqadirov.az/en/projects/reform-mydata) | Digital transformation company — Cisco networking, cybersecurity, IT consulting | React, Vite, Tailwind |
| [ZM Tech](https://www.nurlanqadirov.az/en/projects/zm-tech) | IT services company — four service tracks in a tabbed panel | React, Vite, Tailwind |
| [E-Partners](https://www.nurlanqadirov.az/en/projects/e-partners) | 360° business consultancy landing page | HTML, CSS, JavaScript — no framework |
| [Dəniz Restaurant](https://www.nurlanqadirov.az/en/projects/deniz-qr-menu) | Trilingual QR menu, 14 categories, built for weak restaurant Wi-Fi | React, Vite, Tailwind |

---

## Stack

**Frontend** — React · Next.js (App Router) · TypeScript · Tailwind CSS · Redux · Framer Motion · Vite

**Backend** — Next.js route handlers · Node.js · Prisma · SQLite · REST API design · JWT authentication

**Infrastructure** — VPS deployment · Nginx reverse proxy · PM2 · Vercel

**Also** — technical SEO · structured data (JSON-LD) · Core Web Vitals · multilingual architecture (hreflang, per-locale routing) · web accessibility

---

## How I work

A few things that are defaults in my projects rather than extras:

- **Authentication tokens go in `httpOnly` cookies, not `localStorage`** — an XSS hole anywhere on a site should not hand over an admin session. Auth checks live inside every route handler, not only in middleware; hiding an interface is not protection.
- **Clients manage their own content.** If a price change or a new blog post requires a developer, the site is stale within three months. Every project that needs one gets a real admin panel.
- **Technology sized to the load.** Harmal runs on SQLite and Aristocrat runs on JSON files — both deliberate, both explained in their case studies. The hard part of engineering is not adding technology, it's the discipline of not adding what isn't needed.
- **Structured data on every page**, so search engines and AI assistants read facts rather than infer them.

---

## Contact

- 🌐 Portfolio & case studies — [nurlanqadirov.az](https://www.nurlanqadirov.az)
- 💼 LinkedIn — [nurlan-qadirov](https://www.linkedin.com/in/nurlan-qadirov-617470315/)
- 💬 WhatsApp — [+994 50 454 41 11](https://wa.me/994504544111)
- ✉️ Email — nurlanqadirovv4@gmail.com

Available for freelance and contract work, remotely or on-site in Baku.
