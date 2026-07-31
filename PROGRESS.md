# CarPlates Case Study — Progress Recap

## Project
Single-page HTML design case study for **CarPlates**, an iOS license plate tracker app.

**Active file:** `index.html` (previously `index2.html` — old `index.html` was deleted and `index2.html` renamed)  
**Path:** `/Users/lukasholy/Downloads/02 Car Plates/carplates/`  
**Live:** https://cute-pithivier-cb7324.netlify.app  
**Last updated:** May 2026

---

## Tech Stack
- Single-file HTML/CSS (no build tools)
- CSS custom properties, Grid, Flexbox, `clamp()` for fluid typography and spacing
- Scroll-reveal via `IntersectionObserver` (`.reveal` / `.reveal.in`)
- **Fonts:** General Sans (Fontshare) + Newsreader + JetBrains Mono (Google Fonts)
- **Images:** `/images/` folder (jpg/png)

---

## CSS Variables
```css
--bg: #fafaf7;
--ink: #111111;
--ink-soft: #4a4a4a;
--ink-muted: #8a8a8a;   /* updated from #8a8a85 */
--line: #e8e6df;
--accent: #c20003;
--paper: #f3f1ea;
--font-display: 'General Sans', sans-serif;
--font-body: 'Newsreader', serif;
--font-mono: 'JetBrains Mono', monospace;
--max-w: 1280px;
--pad-x: clamp(20px, 5vw, 80px);
```

---

## Page Structure

| # | Section | Key content |
|---|---------|-------------|
| — | Topstrip | `car plates` · `04/2026` |
| — | Hero | App icon + H1 "Car Plates", italic subtitle, hero-meta (Role / Platform / Stack / Year) |
| — | Rule | — |
| 01 | Story | Body copy + `3d_mockup.jpg` (inside section, max-width 800px) |
| — | Rule | — |
| 02 | Problem Statement | Italic quote paragraph + body copy + `plates_in_notes.jpg` (inside section, max-width 800px) |
| — | Rule | — |
| 03 | Design | Section title "From paper to Figma." + 3 subsections: 3.1 Zero Fidelity (`design_paper.jpg`), 3.2 Low Fidelity (`design_low_fidelity.jpg`), 3.3 High Fidelity (8-image hifi-grid) |
| — | Rule | — |
| 04 | Theming | Body copy + theme-grid (10 colour themes) |
| — | Rule | — |
| 05 | Specification | Body copy + 4 spec-blocks with annotated screenshots |
| — | Rule | — |
| 06 | Roadmap | Body copy + 4-card grid (MVP → v1.0 → v1.1 Current → v1.2 Planned) |
| — | Rule | — |
| 07 | Closing | Dark section — name, "Designer & vibe coder.", date, LinkedIn link |

---

## Key Layout Rules

### Content width
Everything is capped at **760px** and centered with `margin: auto`. Applies to:
- `.hero-grid`, `.hero-label`, `.hero-sub`, `.hero-meta`
- `.section-num`, `.section-subnum`, `.section-title`, `.section-subtitle`
- `.why-body`, `.roadmap-grid`, `.spec-block`, `.tech-closing`

The outer `.wrap` uses `max-width: 1280px` (full-page container with `--pad-x` padding).

### Images
Images in sections 01 and 02 sit **inside the `<section>` but outside `.wrap`**, flush to section edges:
| Image | Location | max-width |
|-------|----------|-----------|
| `3d_mockup.jpg` | Inside section 01, outside `.wrap` | 800px |
| `plates_in_notes.jpg` | Inside section 02, outside `.wrap` | 800px |
| `design_paper.jpg` | Inside `.wrap` in section 03 | 800px |
| `design_low_fidelity.jpg` | Inside `.wrap` in section 03 | 800px |
| `hero.jpg` | **Removed** | — |

All image wrappers: `display: flex; justify-content: center; margin-top: clamp(32px, 5vw, 64px)`

### Typography scale
| Element | Font size |
|---------|-----------|
| H1 | `clamp(56px, 10vw, 140px)` |
| `.hero-sub` | `clamp(20px, 2.2vw, 28px)` — italic, color `var(--ink)` |
| `.section-title` | `clamp(40px, 6vw, 72px)` — weight 300 |
| `.section-subtitle` | `clamp(28px, 4vw, 40px)` — weight 300 (used for subsection h2s in section 03) |
| `.why-body p` | `clamp(22px, 2.4vw, 28px)` — color `var(--ink)`, `text-align: justify` |
| `.hero-label`, `.section-num`, `.topstrip` | `clamp(12px, 1.4vw, 16px)` |
| `.section-subnum` | `clamp(11px, 1.2vw, 14px)` |
| `.hero-meta` | `clamp(12px, 1.4vw, 16px)` |

### Spacing system
- **Section padding:** `clamp(64px, 10vw, 128px) 0` (symmetric top and bottom)
- **Section-num → h2 gap:** `margin-bottom: 24px` on `.section-num`
- **h2 → why-body gap:** `margin-top: 24px` on `.why-body`
- **why-body → image gap:** `margin-top: clamp(32px, 5vw, 64px)` on image wrapper
- **Image → next subsection gap:** `margin-top: 88px` on `.section-subnum` (3.2, 3.3)

### Dash / accent line widths
| Element | `::before` width |
|---------|-----------------|
| `.hero-label::before` | 30px |
| `.section-num::before` | 30px, color `var(--accent)` |
| `.section-subnum::before` | 15px, color `#8a8a8a` |
| `.spec-block-label::before` | 15px, color `var(--accent)` |
| `.tech-closing-eyebrow::before` | 30px, color `var(--accent)` |

---

## Responsive Breakpoints
| Breakpoint | Effect |
|-----------|--------|
| < 449px | Hero icon rotation removed (overflow fix) |
| < 680px | `.hero-meta` switches from flex row to 2×2 grid |
| ≥ 700px | `.hifi-grid` → 4 columns |
| ≥ 600px | `.roadmap-grid` → 2 columns |
| ≥ 1000px | `.roadmap-grid` → 4 columns |

---

## Notable CSS Classes (index2.html)
| Class | Purpose |
|-------|---------|
| `.wrap` | Max-width 1280px container with `--pad-x` padding |
| `.rule` | Horizontal separator — `::after` pseudo-element approach |
| `.reveal` | Scroll-reveal: fades + slides in via IntersectionObserver |
| `.section-title` | Large section heading — `clamp(40px, 6vw, 72px)` |
| `.section-subtitle` | Smaller subsection heading — `clamp(28px, 4vw, 40px)` — new in index2 |
| `.section-num` | Mono label with red dash `::before` |
| `.section-subnum` | Smaller mono label with grey dash `::before` — used in section 03 |
| `.spec-block-label` | Restyled to match `.section-num` with red `::before` dash |
| `.spec-block-title` | Restyled to match `.section-subtitle` — weight 300, not italic |
| `.why-body p.italic` | Italic paragraph variant — used for the quote in section 02 |
| `.img-centered` | Defined but unused — images use inline styles |

---

## All Work Completed on index2.html

### Session 1 — Design system overhaul
1. **CSS variables** — `--ink-muted` corrected to `#8a8a8a`; all hardcoded muted colors unified
2. **Topstrip** — dot 6→7px; font-size → `clamp(12px, 1.4vw, 16px)`; color `#8a8a8a`
3. **Hero** — padding → `clamp(64px, 10vw, 128px) 0`; `.hero-label` margin-bottom 32→16px, `::before` width 40→30px; `.hero-sub` margin-top 40→16px, color → `var(--ink)`; `.hero-meta` margin-top 56→48px; breakpoint 529→680px
4. **Section padding** — global `.section` → `clamp(64px, 10vw, 128px) 0`
5. **Section-num** — `::before` width 30px; color `#8a8a8a`
6. **Section-subnum** — `::before` width 15px, color `#8a8a8a`; added `font-weight: 400`
7. **Why-body** — font-size max 30→28px; `p + p` color override removed; `text-align: justify` kept
8. **`.section-subtitle`** — new class at `clamp(28px, 4vw, 40px)`, weight 300; applied to all 3 subsection h2s in section 03
9. **Section 03** — inserted "From paper to Figma." `.section-title` h2 between section-num and first subsection
10. **Spec blocks** — `.spec-block-label` restyled to match section-num (fluid size, red `::before` dash); `.spec-block-title` restyled to match section-subtitle (weight 300, not italic, larger)
11. **Closing section** — eyebrow `::before` 30px; descriptor size → `clamp(22px, 2.4vw, 28px)`, color `#979797`; date and link restyled to match section-num, colors `#979797` / `#ffffff`

### Session 2 — Structure and image placement
12. **`hero.jpg` removed** — wrapper div deleted entirely
13. **`3d_mockup.jpg` moved** — from section 06 into section 01 (inside `<section>`, outside `.wrap`)
14. **`plates_in_notes.jpg` moved** — from standalone wrapper into section 02 (inside `<section>`, outside `.wrap`)
15. **Italic logic** — `.why-body p + p { font-style: italic }` removed; replaced with `.why-body p.italic`; applied to quote paragraph in section 02

### Session 3 — Spacing refinement
16. **Image wrapper spacing** — all image wrappers changed from fixed `88px` to `clamp(32px, 5vw, 64px)`
17. **Section 03 why-body** — removed `margin-bottom: 88px` from all three; spacing now handled by image wrapper `margin-top`
18. **Hifi-grid** — inline `style="margin-top: clamp(32px, 5vw, 64px)"` added to override CSS default
19. **Theme-grid and spec-stack** — `margin-top: 32px` → `clamp(32px, 5vw, 64px)`

---

## Known Unused CSS
- `.section-head` and its media query
- `.img-centered`
- `.stage`, `.stage-head`, `.stage-label`, `.stage-title`, `.stage-desc`, `.stage-img` — carried over, unused
- `.section-num.centered` / `.section-title.centered` — only sections 01–02 use these

---

## Possible Next Steps
- Add favicon
- Add `<link rel="canonical">` tag
- Clean up unused CSS (`.section-head`, `.img-centered`, `.stage-*`)
- Dark mode support
- Deploy index2.html to Netlify (replace or alongside index.html)
