# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page portfolio website for garychen, a cross-media art student. The design follows the minimalist aesthetic of Seoul-based design studio **Press Room** (press-room.kr).

## Development

This is a static HTML website with no build process. To preview:

```bash
# Option 1: Direct file open
open index.html

# Option 2: Simple HTTP server
python3 -m http.server 8080
# Then visit http://localhost:8080
```

## Design System

### Color Variables (CSS Custom Properties)

```css
/* Light mode (default) */
--color-bg: #ffffff
--color-text: #1a1a1a
--color-text-secondary: #666666
--color-text-tertiary: #999999
--color-border: #e5e5e5
--color-accent: #0066ff
--cursor-stroke: #1a1a1a

/* Dark mode [data-theme="dark"] */
--color-bg: #0a0a0a
--color-text: #f5f5f5
--color-text-secondary: #a0a0a0
--color-border: #2a2a2a
--color-accent: #3d8bff
--cursor-stroke: #f5f5f5
```

### Typography

- **Primary font**: Inter + Noto Sans SC (loaded from Google Fonts)
- **Base size**: 14px
- **Line height**: 1.6
- **Section labels**: 11px, uppercase, letter-spacing 0.15em

### Spacing Scale

```css
--spacing-xs: 8px
--spacing-sm: 16px
--spacing-md: 24px
--spacing-lg: 48px
--spacing-xl: 80px
--spacing-xxl: 120px
```

## Key Features

### 1. Custom Cursor
- SVG-based cursor shaped like calligraphic Chinese character "陈" (Chen)
- Size: 120px x 120px
- Features blinking eyes with 4-second animation cycle
- Uses CSS variables for theme-aware coloring
- Hidden on mobile (768px breakpoint)
- Hover effects: scales to 1.15x on interactive elements, 1.3x on theme toggle button

### 2. Theme Toggle with Ink Spread Animation
- Fixed position button (bottom-right corner) with same "陈" character design
- Click triggers ink-spread animation before theme switch
- Theme preference persisted in localStorage
- Key element: `data-theme` attribute on `<html>`

### 3. Photo Preview Feature
- Click on "garychen" main title to toggle photo preview
- Photo (我.jpg) appears at mouse position with 200x200px size
- Uses `photo-preview` class with fixed positioning

### 4. Bilingual Content Pattern
All content follows bilingual presentation:
- Chinese (primary) + English or Korean (secondary)
- Pattern: `Title / Title` or `Label / 라벨`
- Small labels use uppercase with wide letter-spacing

### 5. Layout Structure

```
header (fixed, glassmorphism)
├── nav
│   ├── .logo
│   └── .nav-links

main
├── .intro-section (2-column grid)
│   ├── .intro-left (sticky)
│   │   ├── .intro-name (clickable for photo)
│   │   ├── .photo-preview
│   │   └── .intro-description
│   └── .intro-right
│       └── .philosophy-box
├── .works-section
│   └── .works-grid (3-column → 2-column → 1-column responsive)
└── footer
    └── .footer-content (3-column grid)
```

### 6. Work Card Structure

Each work item (`.work-item`) contains:
- `.work-image-wrapper` (1:1 square aspect ratio, contains image + overlay)
- `.work-info`
  - `.work-category` (bilingual, uppercase)
  - `.work-title` (Chinese)
  - `.work-title-ko` (English/Korean)
  - `.work-description`

### 7. Sub-page: LONG Album

Located at `long/index.html`:
- Music album page for "中国龙" project
- 17 tracks with bilingual titles
- Features:
  - Same custom cursor ("陈" character)
  - Dragon-shaped progress bar (wave path with dragon head)
  - Audio player with time display
  - Click track to play, click progress bar to seek

## Responsive Breakpoints

- **1024px**: Works grid changes from 3 to 2 columns
- **768px**: 
  - Single column layout
  - Intro section stacks vertically
  - Custom cursor disabled
  - Work images remain 1:1 aspect ratio

## Adding/Modifying Works

To add a new work item, copy this template within `.works-grid`:

```html
<article class="work-item animate-in delay-N">
    <div class="work-image-wrapper">
        <img src="filename.jpg" alt="Description" class="work-image">
        <div class="work-overlay">
            <span class="work-view-btn">View Project</span>
        </div>
    </div>
    <div class="work-info">
        <p class="work-category">Category / 카테고리</p>
        <h3 class="work-title">《中文标题》</h3>
        <p class="work-title-ko">English Title</p>
        <p class="work-description">Description text</p>
    </div>
</article>
```

Place images in the same directory as `index.html` and reference by filename.

## Current Works

1. **《中国龙》/ Asian Dragon** - Visual Art (links to LONG album sub-page)
2. **《回声的梦》/ Echo's Dream** - Mixed Media
3. **《童梦》/ Childhood Dream** - Visual Art

## File Structure

```
my-site/
├── index.html              # Main portfolio page
├── CLAUDE.md              # This file
├── 我.jpg                 # Photo for preview feature
├── Dragon.jpg             # Work 1 image
├── echo2.jpg              # Work 2 image
├── DOMU2.png              # Work 3 image
└── long/
    ├── index.html         # Album sub-page
    └── [17 audio files]   # Album tracks (.wav)
```
