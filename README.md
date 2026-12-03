# Aozora Japanese Restaurant

Official website development project for **Aozora Japanese Restaurant**, a family-owned Japanese restaurant established in 2014 in Lakeside-6, Pokhara, Nepal.

This is an ongoing, real-world software engineering project focused on designing, developing, deploying, and maintaining the restaurant's website and future digital services.

**Development Started:** August 2026  
**Previous Version:** 1.x — Static Website  
**Current Version:** 2.01 — Modern Frontend
**Status:** Deployed for testing and development  
**Developers:** Nirmal Moktan and Binita Shrestha  
**Hosting:** Cloudflare Pages

### Live Website

**https://aozora-restaurant.pages.dev/**

The current website is deployed for development and testing. The next version (V3) launch is planned after the next major redesign: online table reservation.

---

## Version 1 — Static Website

The first version of Aozora's website was developed using HTML5, CSS3, and JavaScript.

It establishes the restaurant's online presence and serves as the foundation for future full-stack development.


### Features

- Restaurant homepage with branding, introduction, and business information.
- Responsive navigation with a hamburger menu for mobile devices.
- Homepage banner optimized for desktop and mobile screens.
- Automatically scrolling food photography gallery.
- Digital menu displaying 10 pages of Japanese dishes and drinks.
- HTML/CSS price overlays allowing price updates without modifying original menu photographs.
- Restaurant location, contact information, and operating hours.
- Google Maps integration for directions.
- Facebook link for restaurant updates.
- Link to the restaurant's existing third-party online ordering service.
- Automatic deployment to Cloudflare Pages through GitHub integration.

## Screenshots

The following screenshots document the original HTML/CSS website before migration to Next.js frontend architecture.

### Desktop Homepage

![Aozora Restaurant Desktop Homepage](docs/screenshots/v1/desktop-home.png)

### Mobile Homepage

![Aozora Restaurant Mobile Homepage](docs/screenshots/v1/mobile-home.png)

### Digital Menu

![Aozora Restaurant Digital Menu](docs/screenshots/v1/desktop-menu.png)

These screenshots are preserved to document the website's development history and demonstrate improvements across future versions.

---

## Version 2 — Modern Frontend (Current)

Version 2 rebuilds the Aozora website using **Next.js**, **React**, **TypeScript**, and **Tailwind CSS**, exported as a fast, optimized static site on Cloudflare Pages.

It replaces the static menu image overlays with structured TypeScript data, reusable UI components, and optimized media for faster mobile loading.

### Features

- Component-based architecture with reusable homepage (`HeroBanner`, `AboutUs`, `ContactUs`) and navigation (`SiteHeader`) components.
- Smooth-scroll anchor navigation for About and Contact sections.
- Structured, category-based digital menu (`menuItems.ts`) covering 11 food and drink categories with 60 plus dish names, descriptions, and pricing.
- Bulk-optimized `.webp` food photography with transparency for significantly faster mobile load times.
- Mobile-first responsive layout built with Tailwind CSS.
- Static site export (`output: "export"`) for zero-cost, high-speed global delivery on Cloudflare Pages.

### Screenshots (Version 2)

#### Desktop Homepage

![Aozora Restaurant V2 Desktop Homepage](docs/screenshots/v2/desktop-home.png)

#### Mobile Homepage

![Aozora Restaurant V2 Mobile Homepage](docs/screenshots/v2/mobile-home.png)

#### Digital Menu Desktop

![Aozora Restaurant V2 Digital Menu](docs/screenshots/v2/desktop-menu.png)

#### Digital Menu Mobile

![Aozora Restaurant V2 Digital Menu](docs/screenshots/v2/mobile-menu.png)

---

## Technologies Used

### Version 2 (Current)

- **Next.js (App Router)** — React framework and static site generation (`output: "export"`).
- **React** — Component-based UI architecture.
- **TypeScript** — Type-safe data models and component props.
- **Tailwind CSS** — Utility-first responsive styling.
- **Sharp** — Image optimization pipeline for `.webp` conversion.
- **Git & GitHub** — Source control, feature branches, and collaborative workflow.
- **Cloudflare Pages** — Static hosting and automated CI/CD deployments.

### Version 1 (Legacy)

- **HTML5**, **CSS3**, and **JavaScript** — Initial static website structure, styling, and mobile navigation.

---
## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/binita-shrestha/aozora-restaurant.git
cd aozora-restaurant/web
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Production Build

To verify that the application builds successfully:

```bash
npm run build
```

## Project Structure

```text
Aozora/
├── docs/
│   └── screenshots/
│       ├── v1/
│       └── v2/
├── web/
│   ├── public/
│   │   ├── fonts/               # Local Agrave Pro font files
│   │   └── images/              # Logo and optimized .webp food photography
│   ├── src/
│   │   ├── app/                 # Next.js App Router pages (/, /menu)
│   │   ├── components/
│   │   │   ├── homepage/        # HeroBanner, AboutUs, ContactUs
│   │   │   ├── menupage/        # Menu layout and item card components
│   │   │   └── SiteHeader.tsx
│   │   ├── data/
│   │   │   └── menuItems.ts     # Structured menu catalog
│   │   └── types/               # TypeScript interfaces
│   ├── next.config.ts           # Static export configuration
│   └── package.json
└── README.md
```
## Version 3 — Full-Stack Application

The following phase will introduce backend functionality, persistent data storage, and restaurant management features.

**Planned Technologies:**
- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Neon
- Prisma
- Zod
- GitHub Actions
- Vitest and Playwright

**Planned Features:**
- REST API for restaurant data.
- Secure staff authentication.
- PostgreSQL database integration.
- Administrative dashboard.
- Editable menu items, prices, and availability via database.
- Restaurant announcement management.
- Customer feedback collection.
- Business analytics and reporting.
- Automated testing and CI/CD pipelines.

### Potential Future Development

Potential future functionality includes:

- Online table reservations.
- Pickup ordering.
- Reservation and order management for restaurant staff.
- Customer feedback analysis.
- Website traffic and engagement analytics.
- Business performance dashboards.
- Monitoring, database backups, security updates, and ongoing maintenance.

Future features will be prioritized based on the restaurant's operational needs and customer feedback.

---

## Collaboration and Version Control

This application is collaboratively developed and maintained by **Nirmal Moktan and Binita Shrestha**.

Development uses a shared GitHub repository with both developers contributing to the same codebase.

Our development workflow includes:

- Git commits to document changes.
- Feature branches for new functionality.
- Pull requests and code reviews as the project evolves.
- Version tags to preserve major releases.
- Automated deployments through Cloudflare Pages.

Major versions and screenshots will be preserved to document the project's technical evolution.

## Long-Term Goals

The goal is to build and maintain a reliable, accessible, and scalable full-stack application serving Aozora Japanese Restaurant and its customers.

The project will evolve from an informational website into a system supporting restaurant operations, customer interactions, and data-driven business decisions.

Development will focus on:

- Real-world software engineering practices.
- Maintainable and reusable code.
- Mobile-first user experience.
- Security and application reliability.
- Automated testing and deployment.
- Measurable improvements in website performance and customer engagement.
- Long-term maintainability.

---

© 2026 Aozora Japanese Restaurant. All rights reserved.