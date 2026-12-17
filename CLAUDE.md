# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

Static HTML/CSS course — 16 modules taking learners from zero web knowledge to deploying a website. No build tools, no package manager, no JavaScript framework. Open any `.html` file directly in a browser to preview.

## Module Structure

Each module `M##Name/` contains:
- `README.md` — learning guide (The Why?, Core Concepts, Going Further, Guided Practice, Checkpoints)
- `*_example.html` — standalone demo file(s) illustrating the module's Guided Practice

Modules in order:

| Folder | Logical # | Topic |
|--------|-----------|-------|
| M01HTMLFoundations | M01 | HTML document skeleton, common text elements |
| M02LinksAndMedia | M02 | Attributes, links, images, iframe |
| M03ListsAndTables | M03 | Lists, tables |
| M04Forms | M04 | Forms and input elements |
| M05CSSBasics | M05 | CSS selectors, cascade, specificity |
| M06TypographyAndColor | M06 | Typography, color, size units |
| M07StructureAndDisplay | M07 | Semantic HTML, div/span, display property |
| M08BoxModel | M08 | Padding, border, margin, box-sizing |
| M09Position | M09 | CSS position, offset, z-index |
| M10Flexbox | M10 | Flexbox layout |
| M11CSSGrid | M11 | CSS Grid layout |
| M12ResponsiveDesign | M12 | Media queries, mobile-first, fluid units |
| M13Transitions | M13 | CSS transitions and animations |
| M14Bootstrap | M14 | Bootstrap 5 — linking via CDN, component & utility classes |
| M15BootstrapLayoutAndCustomisation | M15 | Bootstrap 5 — grid system in depth, responsive, customisation (CSS variables, colour modes) |
| M16Deployment | M16 | GitHub Pages deployment |

## Conventions

- All CSS lives in a `<style>` block inside `<head>` or as inline `style=""` attributes — no separate `.css` files unless explicitly introduced
- Asset references use relative paths (never absolute `/` paths)
- Main page of any deployable project must be named `index.html`
- Bootstrap is loaded via CDN in M14, not installed locally
- README structure per module: badges → The Why? → Core Concepts → Going Further (collapsible) → Guided Practice → Checkpoints
- Goals section removed — learning objectives are embedded in The Why?

## Content Authoring

Keep language accessible to absolute beginners. Code examples should be minimal and self-contained. Each module targets 1–2 hours of learning time.
