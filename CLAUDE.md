# CLAUDE.md — AI Assistant Guide for book-landing-

## Project Overview

**book-landing-** is a greenfield project for building a book landing page — a single-page marketing site designed to showcase and promote a book. The repository is in its initial bootstrapping phase with no source code or dependencies yet.

## Current State

- **Status:** Pre-development — no framework, dependencies, or source code installed yet
- **Files:** Only this `CLAUDE.md` exists alongside `.git/`
- **Next step:** Choose a tech stack, initialize `package.json`, and scaffold the project

## Repository Structure

```
book-landing-/
├── CLAUDE.md          # This file — AI assistant guide
└── .git/              # Git repository
```

When the project is scaffolded, the expected structure will follow this pattern:

```
book-landing-/
├── CLAUDE.md
├── package.json
├── tsconfig.json           # If using TypeScript
├── vite.config.ts          # Or next.config.js, astro.config.mjs
├── tailwind.config.js      # If using Tailwind CSS
├── .eslintrc.json          # Linting configuration
├── .prettierrc             # Formatting configuration
├── .gitignore
├── public/                 # Static assets (images, fonts, favicon)
│   ├── images/
│   └── fonts/
├── src/
│   ├── components/         # Reusable UI components
│   ├── sections/           # Page sections (hero, about, testimonials, etc.)
│   ├── styles/             # Global styles, variables, utilities
│   ├── assets/             # Imported assets (processed by build tool)
│   └── index.tsx           # Entry point (or pages/ for Next.js/Astro)
└── tests/                  # Test files
```

## Recommended Technology Stack

For a book landing page, prefer lightweight, fast-loading tools:

| Layer | Recommended | Alternatives |
|-------|-------------|-------------|
| **Framework** | Astro or Vite + React | Next.js, plain HTML/CSS |
| **Language** | TypeScript | JavaScript |
| **Styling** | Tailwind CSS | CSS Modules, vanilla CSS |
| **Build Tool** | Vite | Next.js built-in, Astro built-in |
| **Package Manager** | npm | pnpm |
| **Testing** | Vitest + Playwright | Jest, Cypress |
| **Linting** | ESLint + Prettier | Biome |

**Key consideration:** This is a landing page — keep the JS bundle minimal. Prefer static rendering (SSG) over client-side rendering. Every kilobyte matters for page load speed and SEO.

## Development Commands

These commands should be configured in `package.json` once the project is initialized:

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |
| `npm run format` | Run Prettier |
| `npm test` | Run unit/component tests |
| `npm run test:e2e` | Run end-to-end tests |

## Coding Conventions

### General Principles

- **Performance first** — minimize JavaScript, prefer CSS for animations, lazy-load below-the-fold content
- **Accessibility required** — semantic HTML, ARIA labels, keyboard navigation, color contrast compliance (WCAG 2.1 AA)
- **Responsive design** — mobile-first approach, test at 320px, 768px, 1024px, 1440px breakpoints
- **SEO** — proper heading hierarchy (single `<h1>`), meta tags, Open Graph data, structured data (JSON-LD)

### File Naming

- **Directories and non-component files:** kebab-case (`hero-section.css`, `use-scroll.ts`)
- **React/component files:** PascalCase (`HeroSection.tsx`, `BookCover.tsx`)
- **Test files:** co-located with source, named `*.test.ts` or `*.test.tsx`

### Image Optimization

- Use WebP or AVIF formats with fallbacks
- Always specify `width` and `height` attributes to prevent layout shift
- Lazy-load images below the fold (`loading="lazy"`)
- Serve responsive images with `srcset` where appropriate
- Compress all images before committing

### CSS / Styling

- Use design tokens or CSS custom properties for colors, spacing, and typography
- Avoid inline styles except for dynamic values
- Keep specificity low — prefer utility classes or component-scoped styles

### Git Workflow

- **Commit messages:** imperative mood, concise (`Add hero section layout`, `Fix mobile nav overflow`)
- **Commit scope:** one logical change per commit
- **Branch prefixes:** `feature/`, `fix/`, `chore/`, `claude/`

## Page Sections Reference

A book landing page typically includes these sections (implement in order of priority):

| Priority | Section | Key Elements |
|----------|---------|-------------|
| 1 | **Hero** | Book cover image, title, tagline, primary CTA (buy/preorder) |
| 2 | **About the Book** | Synopsis, key themes, what readers will learn |
| 3 | **Purchase Options** | Links to retailers (Amazon, Barnes & Noble, etc.), pricing |
| 4 | **Author Bio** | Photo, credentials, background |
| 5 | **Testimonials** | Reader/critic reviews, star ratings, social proof |
| 6 | **Chapter Preview** | Table of contents or sample chapter excerpt |
| 7 | **Newsletter Signup** | Email capture form for updates |
| 8 | **Footer** | Copyright, social links, privacy policy, contact |

## Testing Strategy

Landing pages need lightweight but targeted testing:

- **Visual regression:** screenshot tests for key breakpoints
- **E2E flows:** CTA button clicks, form submissions (newsletter signup), navigation
- **Accessibility:** automated a11y audits (axe-core) on all sections
- **Performance:** Lighthouse CI checks (target scores: Performance 90+, Accessibility 100, Best Practices 100, SEO 100)

## Deployment

Recommended platforms for static landing pages:

- **Vercel** — zero-config for Next.js/Vite, automatic preview deploys
- **Netlify** — form handling built-in (useful for newsletter signup)
- **Cloudflare Pages** — fast global CDN, generous free tier
- **GitHub Pages** — simplest option for fully static sites

Always verify production builds locally (`npm run build && npm run preview`) before deploying.

## Instructions for AI Assistants

1. **Read before editing** — always read existing files before making changes
2. **Minimal changes** — implement only what is requested; avoid unnecessary refactoring or additions
3. **Performance budget** — avoid heavy libraries; prefer native browser APIs and CSS over JS solutions
4. **Accessibility is non-negotiable** — all interactive elements must be keyboard-accessible with proper ARIA attributes
5. **Update this file** — when adding tooling, dependencies, or conventions, update this CLAUDE.md to reflect the current state
6. **Test your changes** — run the build and any configured linters/tests after making changes
7. **Keep images optimized** — never commit unoptimized images; use appropriate formats and compression
8. **Semantic HTML** — use proper elements (`<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) over generic `<div>` soup
