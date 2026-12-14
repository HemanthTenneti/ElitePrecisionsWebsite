# Elite Precision Technologies Website

Company website for Elite Precision Technologies, a Hyderabad-based maker of precision injection moulds, tooling and plastic components. Built with Next.js, Tailwind CSS and GSAP.

> This is a frontend preview. The contact form shows a local confirmation and doesn't send enquiries yet, and investor documents are marked unavailable until the company supplies them.

## Pages

- **Home**, with shared navigation and footer
- **Expertise:** overview, Healthcare, Consumer, Beauty and Personal Care, and Lighting, Appliances and Automotive
- **About:** About, Vision, Mission and Values, Awards and Recognition, Capabilities, Quality and Compliance, Sustainability, Team
- **Investors**, **Careers** and **Contact**

## Features

- Responsive layout for desktop, tablet and mobile, with a GSAP-animated mobile menu and dropdown panels
- All copy lives in one typed file, `src/content/website.ts`, taken from the company's own profile
- SEO basics: canonical URLs, per-page metadata, Open Graph image, Organization schema (JSON-LD), `robots.txt`, sitemap and favicons
- Placeholder visuals wherever final photos or video are still to come

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Animation | GSAP |
| Icons | Lucide |

## Getting started

```bash
git clone https://github.com/HemanthTenneti/ElitePrecisionsWebsite.git
cd ElitePrecisionsWebsite
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | Lint with ESLint |

## Project structure

```
src/
  app/
    page.tsx          home page
    [...slug]/        every other route (expertise, about, corporate pages)
    layout.tsx        metadata, Organization schema, header and footer
    robots.ts, sitemap.ts
  components/
    Header.tsx, Footer.tsx, Placeholder.tsx
    pages/            About, Corporate and Expertise page components
  content/
    website.ts        all site copy
public/               logo, favicon and social preview image
```

See [PLAN.md](PLAN.md) for the build plan and the checks that were run.
