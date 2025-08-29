# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Start Development Server
```bash
npm run dev
```
Uses Next.js development server with Turbopack for fast rebuilds. Runs on http://localhost:3000

### Build Production
```bash
npm run build
```
Creates production build using Next.js with Turbopack

### Start Production Server
```bash
npm start
```
Runs the production server after building

### Linting
```bash
npm run lint
```
Runs ESLint with Next.js TypeScript configuration

## Project Architecture

### Framework Stack
- **Next.js 15.5.2** with App Router architecture
- **React 19.1.0** with TypeScript support
- **Tailwind CSS 4.x** for styling with PostCSS integration
- **Turbopack** enabled for development and build processes

### Project Structure
- `app/` - Next.js App Router directory containing:
  - `layout.tsx` - Root layout with Geist font loading and global styles
  - `page.tsx` - Home page component
  - `globals.css` - Global CSS with Tailwind imports and dark mode variables
- `public/` - Static assets (SVG icons and images)

### TypeScript Configuration
- Strict mode enabled with ES2017 target
- Path alias `@/*` maps to root directory
- Next.js TypeScript plugin integrated

### Styling System
- Tailwind CSS 4.x with inline theme configuration in globals.css
- CSS variables for background/foreground colors with automatic dark mode
- Geist font family (Sans and Mono variants) loaded via next/font/google

### ESLint Setup
- Next.js core web vitals and TypeScript configurations
- Flat config format with proper ignores for build directories