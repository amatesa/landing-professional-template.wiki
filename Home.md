# Northbridge Coaching – Asset & Client Integration Guide

This document records **how this template was built**, the **design and technical criteria** agreed during the process,
and **step‑by‑step instructions** to adapt the site when working with real clients.

It is intended as an internal reference and a repeatable workflow for future projects.

---

## 1. Design Principles Agreed

### 1.1 Positioning
- Executive, premium, calm.
- High‑stakes decision making.
- Human presence > abstract visuals.
- Minimal but expressive (no decorative noise).

### 1.2 Visual Language
- Dark background with blue accent spectrum.
- Gradients are used to *integrate*, not decorate.
- Photography blends into the background (no boxed images).
- Logos and UI elements must remain readable on dark surfaces.

### 1.3 Color Baseline
Primary dark tone (used across hero overlays):
```
#050b18
```

Accent colors are controlled via CSS tokens only (never hardcoded in components).

---

## 2. Hero Image Workflow

### 2.1 Desktop Hero
**Target size**
- 1920 × 900–1080 px
- Aspect ratio: ~16:9

**Composition rules**
- Subjects placed on the **right third**.
- Left side kept visually calm for headline readability.
- No hard edges or frames.
- Background should naturally fade into dark tones.

**Export**
- Format: WEBP
- Filename: `hero-desktop.webp`
- Stored in: `/assets/`

### 2.2 Mobile Hero
**Target size**
- 768 × 960 px
- Portrait orientation

**Composition rules**
- Faces positioned in upper/middle area.
- Extra negative space at top for nav + headline.
- Stronger vertical gradient than desktop.

**Export**
- Format: WEBP
- Filename: `hero-mobile.webp`
- Stored in: `/assets/`

### 2.3 Gradients (CSS)
Gradients are applied in CSS, **not baked into the image**, to allow tuning.

---

## 3. Client Logos (“Trusted by”)

### 3.1 Strategy Chosen
- Single horizontal row
- No carousel
- Horizontal scroll on small screens

### 3.2 Logo Preparation
- Preferred: SVG or transparent PNG
- Color: white / light monochrome
- Desktop width: 200px
- Mobile width: 160px

### 3.3 Photoshop Cleanup
1. Select subject or logo.
2. Remove background.
3. Export PNG (transparent).
4. Optional: convert to WEBP.

### 3.4 Folder Structure
```
/assets/client/
client-company.png
```

---

## 4. Navigation Rules
- Fixed header
- Semi‑transparent background
- Mobile burger menu with overlay card

---

## 5. Content Structure
- Services: max 3
- Process: always 3 steps
- CTA: one primary action

---

## 6. Adaptation Checklist
- Replace hero images
- Replace logos
- Update links
- Recheck mobile contrast

---

## 7. Philosophy
Calm, credible, executive‑focused.

