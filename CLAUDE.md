# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Website Design Recreation

This repository contains a workflow for recreating website designs from reference images. The project uses a single `index.html` file with inline Tailwind CSS and a Puppeteer-based screenshot tool for validation.

## Commands

- **Take a screenshot:** `npm run screenshot` or `node screenshot.js` — captures the rendered HTML as `screenshot.png` at 1440×900 viewport (full page height)
- **Install dependencies:** `npm install` — required to use Puppeteer for screenshots

## Architecture

- **index.html**: Single-file static HTML page with Tailwind CSS via CDN and inline styles using CSS variables for a design system (colors, spacing, typography)
- **screenshot.js**: Node script using Puppeteer to automate browser screenshots for visual comparison against reference images
- **package.json**: Minimal dependencies (Puppeteer only)

The workflow is iterative: generate/edit HTML → screenshot → compare against reference → fix mismatches → repeat until pixel-perfect.

## Workflow

When the user provides a reference image (screenshot) and optionally some CSS classes or style notes:

1. **Generate** a single `index.html` file using Tailwind CSS (via CDN). Include all content inline — no external files unless requested.
2. **Screenshot** the rendered page using Puppeteer (`npx puppeteer screenshot index.html --fullpage` or equivalent). If the page has distinct sections, capture those individually too.
3. **Compare** your screenshot against the reference image. Check for mismatches in:
   - Spacing and padding (measure in px)
   - Font sizes, weights, and line heights
   - Colors (exact hex values)
   - Alignment and positioning
   - Border radii, shadows, and effects
   - Responsive behavior
   - Image/icon sizing and placement
4. **Fix** every mismatch found. Edit the HTML/Tailwind code.
5. **Re-screenshot** and compare again.
6. **Repeat** steps 3–5 until the result is within ~2–3px of the reference everywhere.

Do NOT stop after one pass. Always do at least 2 comparison rounds. Only stop when the user says so or when no visible differences remain.

## Technical Defaults

- Use Tailwind CSS via CDN (`<script src="https://cdn.tailwindcss.com"></script>`)
- Use placeholder images from `https://placehold.co/` when source images aren't provided
- Mobile-first responsive design
- Single `index.html` file unless the user requests otherwise

## Rules

- Do not add features, sections, or content not present in the reference image
- Match the reference exactly — do not "improve" the design
- If the user provides CSS classes or style tokens, use them verbatim
- Keep code clean but don't over-abstract — inline Tailwind classes are fine
- When comparing screenshots, be specific about what's wrong (e.g., "heading is 32px but reference shows ~24px", "gap between cards is 16px but should be 24px")