# Repository Guidelines

A contributor guide for **herPage** — a full-page scrolling personal portfolio for Mary.

---

## Project Structure & Module Organization

This is a zero-dependency static website. No build tools or package managers are used.

```
herPage/
├── index.html        # Single-page app: markup, styles, and scroll logic
├── assets/           # Hero/background images (PNG, 1672×941)
│   ├── heroPose.png  # Section 1 background
│   └── poses.png     # Section 2 background
└── AGENTS.md         # This contributor guide
```

- **`index.html`** — Contains all HTML, CSS (`<style>` block), and JS (`<script>` block). Each `<section class="page-section">` represents one full-viewport slide.
- **`assets/`** — Background images for each section. Use descriptive camelCase filenames.
Design and build a romantic, modern, minimalist portfolio-style website for my girlfriend Mary.

The website should consist of 4 full-screen scrolling sections, each featuring a different beach photo of Mary from the assets folder. Every section should have its own unique visual composition and mood, while maintaining a cohesive overall design system.

Mary should be introduced through elegant, minimal text as an English/Turkish translator who is kind, adventurous, graceful, and warm.

Functional requirements:
- Smooth full-page vertical scrolling
- Keyboard arrow navigation handled with JavaScript
- Responsive design for desktop and mobile
- Subtle section-based animations and transitions

Visual requirements:
- Clean, premium, minimalist aesthetic
- Soft romantic feel with cinematic presentation
- Careful text placement to avoid covering important parts of the photos, especially her dress or detailed beach backgrounds
- Use gradient overlays, alignment shifts, and spacing to preserve readability
- Each section should feel slightly different in layout (text left, text right, centered, split composition, etc.)

Suggested section structure:
1. Hero introduction
2. About her personality and profession
3. Adventure/lifestyle impression
4. Closing section with a memorable final message

Make the final result feel intimate, elegant, and emotionally polished.
