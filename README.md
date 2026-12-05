# Nakshatra Pachpund — The Marketing Playground

A personal, photo-anchored marketing portfolio built with **React, TypeScript, Tailwind CSS, Framer Motion, and GSAP**.

## Brand Colour Identity

- **Cherry Red**: `#F6345A`
- **Butter Yellow**: `#FFF0A3`
- **Ink Black**: `#252525`
- **Warm Cream**: `#F8F6EC`

## Quick Start

```bash
npm install
npm run dev
```

Build & lint for production:

```bash
npm run build
npm run lint
```

## Photography & Personal Configuration

Personal details and verified links live in [`src/data/profile.ts`](src/data/profile.ts):

- **Full-Bleed Hero Photograph**: `public/assets/nakshatra-hero-bg.jpg` (processed from `nakshatra Photo.jpeg`)
- **Scrapbook Close-Up Polaroid**: `public/assets/nakshatra-closeup.jpg`
- **Monochrome Editorial Portrait**: `public/assets/nakshatra-portrait-bw.jpg`
- **White-Bordered Cutout Sticker**: `public/assets/nakshatra-cutout.png`
- **Email & LinkedIn**: Set `email` and your exact `linkedinUrl` in `PROFILE_CONFIG` inside [`src/data/profile.ts`](src/data/profile.ts).

## Project Structure

- `src/components/Navigation.tsx` — Ink Black sticky navigation with active section tracking & mobile drawer
- `src/components/Hero.tsx` — Full-screen photo-anchored hero with Cherry Red & Butter Yellow typography
- `src/components/About.tsx` — Butter Yellow scrapbook diary with Polaroids, cutout sticker & pinned notes
- `src/components/WhatIDo.tsx` — Warm Cream capability grid with Cherry Red numerals & Butter Yellow cards
- `src/components/Projects.tsx` & `src/components/CaseStudyModal.tsx` — Interactive Work Showcase & 5 full case studies
- `src/components/Experience.tsx` — Butter Yellow vertical editorial timeline of 6 roles
- `src/components/Skills.tsx` — Warm Cream interactive skills matrix with Cherry Red categories
- `src/components/MarketingBrain.tsx` — Cherry Red *Consumer Behaviour Files* with oversized Ink Black typography & scrolling strip
- `src/components/Education.tsx` — Butter Yellow education & verified certifications showcase
- `src/components/Contact.tsx` & `src/components/Footer.tsx` — Ink Black contact & brief composer + Warm Cream editorial footer
