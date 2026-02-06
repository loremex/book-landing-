# CLAUDE.md — AI Assistant Guide for book-landing-

## Project Overview

**book-landing-** is a book landing page project. This repository is currently in its initial state and will be built out with web technologies for showcasing and promoting a book.

## Repository Status

This is a freshly initialized repository. As the project evolves, this document should be updated to reflect the actual tooling, structure, and conventions adopted.

## Expected Technology Stack

Based on the project type (book landing page), the following stack is likely:

- **Framework:** React, Next.js, Astro, or static HTML/CSS
- **Styling:** Tailwind CSS, CSS Modules, or styled-components
- **Build Tool:** Vite, Next.js, or similar
- **Package Manager:** npm or pnpm
- **Language:** TypeScript or JavaScript

> **Update this section** once the tech stack is chosen and dependencies are installed.

## Project Structure

```
book-landing-/
├── CLAUDE.md          # This file — AI assistant guide
└── .git/              # Git repository metadata
```

> **Update this section** as the project structure grows (e.g., `src/`, `public/`, `components/`, etc.).

## Development Commands

> **Fill in** once `package.json` and build tooling are configured.

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run lint` | Run linter |
| `npm test` | Run tests |

## Coding Conventions

### General

- Keep the landing page performant — minimize JavaScript bundle size
- Prioritize accessibility (semantic HTML, ARIA labels, keyboard navigation)
- Ensure responsive design across mobile, tablet, and desktop viewports
- Optimize images (use WebP/AVIF, provide width/height, lazy-load below the fold)

### File Naming

- Use kebab-case for file and directory names (e.g., `hero-section.tsx`)
- Use PascalCase for React/component files if the framework convention requires it

### Git Workflow

- Write clear, concise commit messages in imperative mood (e.g., "Add hero section layout")
- Keep commits focused — one logical change per commit
- Branch naming: `feature/`, `fix/`, `chore/` prefixes

## Key Sections (Typical Book Landing Page)

A book landing page typically includes these sections — use this as a reference when building:

1. **Hero** — Book cover, title, tagline, primary CTA (buy/preorder)
2. **About the Book** — Synopsis or description
3. **Author Bio** — Photo and background
4. **Testimonials/Reviews** — Social proof and endorsements
5. **Chapter Preview / Table of Contents** — Sneak peek of content
6. **Purchase Options** — Links to retailers (Amazon, etc.)
7. **Newsletter Signup** — Email capture for updates
8. **Footer** — Copyright, social links, legal

## Testing

> **Update** once a testing framework is adopted.

- Prefer lightweight testing for landing pages (e.g., Vitest or Playwright for E2E)
- Test critical user flows: CTA clicks, form submissions, responsive breakpoints

## Deployment

> **Update** once a hosting/deployment strategy is chosen.

Common options for landing pages:
- Vercel, Netlify, Cloudflare Pages, or GitHub Pages
- Ensure production builds are tested before deploy

## Notes for AI Assistants

- **Read before editing:** Always read existing files before proposing changes.
- **Minimal changes:** Make only the changes requested. Avoid unnecessary refactoring.
- **Performance matters:** This is a landing page — every kilobyte counts. Avoid heavy libraries.
- **Accessibility:** All interactive elements must be keyboard-accessible with proper ARIA attributes.
- **SEO:** Use semantic HTML, proper heading hierarchy, meta tags, and Open Graph data.
- **Update this file:** When adding new tooling, dependencies, or conventions, update this CLAUDE.md to keep it current.
