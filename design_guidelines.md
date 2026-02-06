# Photography Portfolio Design Guidelines

## Design Approach
**Reference-Based Approach** inspired by premium photography portfolio platforms (Behance, Adobe Portfolio, Unsplash photographer profiles). Photography is the hero - all design decisions prioritize showcasing imagery with minimal distraction.

## Core Design Principles
1. **Image-First Philosophy**: Photography dominates every view with generous sizing and breathing room
2. **Elegant Minimalism**: Clean, sophisticated UI that recedes to let work speak
3. **Professional Credibility**: Typography and layout convey serious artistic practice
4. **Seamless Navigation**: Fluid movement between projects without jarring transitions

---

## Typography System

**Primary Font**: Cormorant Garamond (serif) for headlines - elegant, editorial feel
**Secondary Font**: Inter (sans-serif) for body text and UI - clean readability

**Hierarchy**:
- Hero Title: 4xl to 6xl (responsive), font-light
- Project Titles: 3xl to 4xl, font-light
- Section Headers: 2xl, font-normal
- Body Text: base to lg, font-light, generous line-height (1.7)
- Metadata/Captions: sm, font-light, tracking-wide, uppercase

---

## Layout System

**Spacing Units**: Tailwind units of 4, 6, 8, 12, 16, 24, 32
- Consistent section padding: py-16 mobile, py-24 desktop
- Gallery spacing: gap-6 to gap-8
- Content max-width: max-w-6xl for full layouts, max-w-4xl for text

**Grid Strategy**:
- Homepage: Asymmetric masonry grid (Pinterest-style)
- Portfolio Overview: 2-column grid (mobile: 1, tablet: 2, desktop: 2-3)
- Project Pages: Full-width immersive layouts

---

## Page-Specific Layouts

### Homepage (Hero Approach)
Full-width cinematic hero section featuring a standout photograph with:
- Large hero image (70vh minimum)
- Photographer name overlaid (bottom-left or center, large elegant typography)
- Subtle tagline beneath name
- Blurred background buttons: "View Portfolio" (primary) and "Contact" (secondary)
- Smooth scroll indicator at bottom

Below hero: Featured projects in masonry grid (3-4 select works, unequal heights for visual interest)

### Portfolio Section
Grid of project cards (2-3 columns desktop, 1-2 mobile):
- Each card: Featured project image (16:9 or 3:4 ratio)
- Project title below image
- Subtle category tag (e.g., "Editorial", "Landscape", "Portrait")
- Hover: Gentle image scale (1.02) with overlay revealing project count ("12 Photos")

### Individual Project Pages
Immersive storytelling layout:
- Project header: Full-width featured image with title/description overlaid on blur panel
- Description section: Centered, max-w-3xl, generous padding
- Photo gallery: Mixed layouts per project
  - Option 1: Full-width stacked (each photo gets full attention)
  - Option 2: Masonry grid with varying sizes
  - Option 3: 2-column grid for pairs/series
- Image spacing: gap-8 to gap-12 for breathing room
- Lightbox view on click (full-screen image viewer)

### About Section
Two-column layout (desktop):
- Left: Professional portrait photograph (fixed aspect ratio)
- Right: Bio text (max-w-prose), generous line-height
- Below: Optional additional images showcasing process/workspace
Mobile: Stacks to single column

### Contact Section
Centered, elegant form presentation:
- Max-width form container (max-w-2xl)
- Form fields: Name, Email, Project Type (dropdown), Message
- Input styling: Minimal borders, generous padding (p-4), focused on typography
- Contact details sidebar (email, social links) - or below form on mobile
- Professional email signature format

---

## Component Library

### Navigation
Fixed top navigation, minimal height:
- Logo/Name (left)
- Navigation links (center or right): Home, Portfolio, About, Contact
- Transparent background initially, becomes solid on scroll
- Mobile: Hamburger menu with full-screen overlay

### Image Galleries
- Lazy loading implementation
- Responsive image sizing with srcset
- Aspect ratio preservation
- Lightbox modal: Full-screen view, arrow navigation, close button

### Project Cards
- Consistent aspect ratios within each grid
- Subtle hover states (scale or overlay)
- Clean typography hierarchy

### Buttons
- Primary: Large padding (px-8 py-3), rounded-md
- Secondary: Outlined style, same padding
- When on images: Backdrop blur (backdrop-blur-sm), semi-transparent background

### Footer
Minimal design:
- Copyright notice
- Social media icons (photography-relevant: Instagram, Behance, etc.)
- Secondary navigation links
- Centered layout, py-12

---

## Images

**Hero Section**: Use one stunning signature photograph - should represent photographer's best work and style. Full-width, 70-80vh height, optimized for web.

**Portfolio Cards**: Each project needs one representative hero image - choose most compelling shot from each series.

**Project Galleries**: 6-15 images per project, curated selection showing range and cohesion.

**About Section**: Professional portrait or workspace photo conveying personality and professionalism.

All images should be high-resolution, properly compressed, with consistent color treatment across the portfolio.

---

## Animations
Minimal, refined interactions only:
- Smooth page transitions (fade)
- Image hover: Subtle scale (1.02)
- Lightbox: Fade in/out
- Scroll indicator: Gentle pulse
- No autoplay, no carousels, no excessive motion

---

## Mobile Considerations
- Single-column layouts for all sections
- Stacked navigation (hamburger menu)
- Touch-optimized image galleries (swipe for lightbox navigation)
- Maintain generous spacing even on smaller screens
- Larger tap targets for all interactive elements