# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Landing page for **Maga Distribución**, a hardware/industrial supplies distributor based in Apodaca, N.L., México. The goal is attracting new clients via a single-page marketing site with a WhatsApp CTA.

Client requirements and copy live in `docs/requerimientos.md` — always consult it before touching content.

## Commands

```bash
pnpm dev        # Dev server at localhost:4321
pnpm build      # Production build to ./dist/
pnpm preview    # Preview production build locally
```

Package manager: **pnpm** (not npm or yarn).

## Stack

- **Astro 6** — file-based routing; pages go in `src/pages/`. Each `.astro` file is a route.
- **Tailwind CSS v4** — integrated via `@tailwindcss/vite` Vite plugin (no `tailwind.config.*` file; configuration is CSS-based). Global styles imported in `src/styles/global.css`.
- No component framework (React, Vue, etc.) is installed — keep components as `.astro` files unless a framework is explicitly added.

## Structure

```
src/
  pages/index.astro   # Only page — the entire landing
  styles/global.css   # Tailwind entry point (@import "tailwindcss")
public/
  images/             # image1–8.jpeg + logo.png — use these for all imagery
docs/
  requerimientos.md   # Client brief: sections, copy, contact info, product lines
```

## Sections required (from client brief)

Quiénes Somos · Productos · Proveedores · Propuesta · Contacto

CTA is a **WhatsApp button** pointing to `8140738455` (Marco García).

## Skills

A `frontend-design` skill is installed. Invoke it with `/frontend-design` when designing or redesigning UI to get production-grade, distinctive visual output.
