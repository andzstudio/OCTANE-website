# OCTANE Industries — Presentation Website

<p align="center">
  <a href="https://res.cloudinary.com/dsaykckz6/video/upload/v1771239833/preview-octane_iudbaj.mp4">
    <img src="https://res.cloudinary.com/dsaykckz6/video/upload/so_0,w_1200/v1771239833/preview-octane_iudbaj.jpg" alt="OCTANE Preview"/>
  </a>
</p>

A high-impact presentation website built for a construction & architecture studio.  
The focus is on scroll-driven storytelling, fluid motion, and a strong visual rhythm.

Live preview: https://andz-octane.netlify.app  

---

## Overview

OCTANE is a single-page presentation website designed as a visual experience rather than a static layout.

Core ideas behind the build:

- cinematic hero section with real parallax
- scroll-synced animations
- horizontal scrolling services section
- progressive text reveal
- dynamic portfolio grid with hover expansion
- fixed footer integrated into the layout flow

Everything is built inside a single HTML file using custom CSS and animation logic orchestrated with GSAP.

---

## Tech Stack

- HTML5  
- CSS3 (no framework)  
- Vanilla JavaScript  
- GSAP + ScrollTrigger  
- Lenis (smooth scrolling)

No build tools. No bundlers. No dependencies to install.  
It runs directly in the browser.

---

## Implemented Systems

### 1. Smooth Scroll System  
Lenis-powered smooth scrolling, synchronized with GSAP for consistent animation timing.

### 2. Scroll-Triggered Animations  
Fade, blur, translate, and reveal effects triggered based on viewport position.

### 3. Hero Parallax System  
Layered background movement tied to scroll and cursor position for depth.

### 4. Image Reveal Mechanism  
Vertical overlay image reveal using transform and clipping logic.

### 5. Horizontal Scroll Section  
Pinned section that translates content horizontally while scrolling vertically.

### 6. Expanding Portfolio Grid  
Flex-based cards that dynamically resize on hover using custom easing.

### 7. Scroll-Based Text Fill Effect  
Large headline with animated gradient fill controlled by scroll position.

### 8. Animated Counters  
Statistics animate numerically when entering the viewport.

### 9. Fixed Footer Layout  
Footer positioned fixed and integrated visually with the main content spacing.

---

## Visual Direction

- Dark dominant palette (#131924)
- Controlled contrast between light and dark blocks
- Consistent border radius (20–30px)
- Soft shadows
- Minimal typography
- Generous spacing
- Subtle micro-interactions
- Controlled scaling on hover
- Blur + fade transitions for entrance effects

The direction is clean, architectural, and premium without being overdesigned.

---

## How to Run

1. Clone the repository  
2. Open `index.html` in your browser  

No local server required.

---

## Responsive Behavior

Optimized for:

- Desktop (full animation experience)
- Tablet
- Mobile (horizontal scroll disabled, layout stacked vertically, animations simplified)

---

## Possible Extensions

- Connect contact form to a backend
- CMS integration for portfolio
- Image lazy loading
- Separate CSS and JS into dedicated files
- Modularize animation logic

---

## Notes

Built as a UI + advanced scroll animation exercise, focused on rhythm, composition, and interaction quality.

If used in production, image optimization and JS refactoring into separate files are recommended.

