# AGENTS.md - Kevin Warsh Deep-Dive Project

## Project Overview

Static HTML/CSS website profiling Kevin Warsh with a retro American film aesthetic. No build tools, no package managers, no JavaScript frameworks.

**Tech Stack:** Pure HTML5, CSS3 (vanilla), optional vanilla JS
**Architecture:** Multi-page static site with shared CSS theme

---

## Build / Lint / Test Commands

**No build process required** - this is a static HTML site.

### Development
```bash
# Serve locally (any static server works)
python3 -m http.server 8000
npx serve .
# Or simply open index.html in browser
```

### Validation (Optional)
```bash
# Validate HTML (if html-validate is installed globally)
npx html-validate pages/*.html index.html

# Validate CSS (if installed)
npx stylelint codes/retro-theme.css
```

### No Tests
This project has no test suite. Manual browser testing only.

---

## Code Style Guidelines

### HTML Conventions

**Structure:**
- Use semantic HTML5 elements (`<section>`, `<nav>`, `<header>`, `<footer>`)
- Indent with 4 spaces
- Always include `lang="en"` on `<html>`
- Meta viewport tag required for responsive design
- Link to `../codes/retro-theme.css` from pages, `codes/retro-theme.css` from root

**Naming:**
- Files: `page-name.html` (kebab-case)
- IDs: camelCase (e.g., `floatingBg`)
- Classes: kebab-case (e.g., `section-card`, `timeline-item`)

**Template Pattern:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kevin Warsh: [Page Name]</title>
    <link rel="stylesheet" href="../codes/retro-theme.css">
</head>
<body>
    <div class="floating-bg enhanced-transparency"></div>
    <div class="background-texture"></div>
    <!-- Navigation and content -->
</body>
</html>
```

### CSS Conventions

**Organization:**
- All styles in `codes/retro-theme.css`
- CSS variables in `:root` for theming
- Group related styles with section comments
- Mobile-first responsive design

**Naming:**
- Variables: `--sepia-warm`, `--primary-text` (semantic, kebab-case)
- Classes: `.section-card`, `.timeline-item` (kebab-case, descriptive)
- Utility classes: `.mt-20`, `.center-text` (abbreviated, functional)

**Key Variables (MUST use these):**
```css
--sepia-warm: #8B7355;
--sepia-brown: #704214;
--sepia-cream: #FFF8DC;
--sepia-gold: #DAA520;
--heading-font: 'Bradley Hand', 'Apple Chancery', 'Courier New', monospace;
--body-font: Georgia, 'Times New Roman', serif;
```

**Formatting:**
- 4-space indentation
- Opening brace on same line
- Space after colon in declarations
- Trailing semicolons required

### Content Guidelines

**Research Citations:**
- Use `[Source: X]` format inline
- Add reference files to `references/ref-XXX.md`
- Update `references/bibliography-chicago-author-date.txt`
- Document methodology in `research notes/`

**Typography:**
- Headings: `var(--heading-font)` (Bradley Hand / Apple Chancery)
- Body: `var(--body-font)` (Georgia / Times New Roman)
- Highlight key facts with `<span class="highlight">`

---

## Architecture

```
/
├── index.html                 # Homepage
├── pages/                     # Section pages
│   ├── resume.html
│   ├── personality.html
│   ├── policy.html
│   ├── trump-interactions.html
│   └── anecdotes.html
├── codes/
│   └── retro-theme.css        # ALL styles here
├── references/                # Research documentation
├── research notes/            # Analysis and methodology
└── photo gallery/             # Images and metadata
```

**Key Classes:**
- `.floating-bg` - Background image effect (use `enhanced-transparency` on content pages)
- `.container` - Main content wrapper
- `.section-card` - Navigation cards on homepage
- `.timeline-item` - Chronological entries
- `.highlight` - Emphasized text

---

## Error Handling

- No JavaScript error handling (no JS framework)
- Browser compatibility: Modern browsers only (Chrome, Firefox, Safari, Edge)
- Graceful degradation: Site works without JavaScript
- Image fallbacks: Use CSS background colors if images fail

---

## Design System

**Aesthetic:** Retro American film (Once Upon a Time in America)
**Colors:** Warm sepia tones, vintage gold, aged cream
**Effects:** Film grain overlay, semi-transparent backgrounds
**Responsive:** Mobile (<480px), Tablet (480-768px), Desktop (>768px)

---

## File Naming Conventions

- HTML: `page-name.html` (kebab-case)
- CSS: `theme-name.css` (kebab-case)
- References: `ref-XXX-source-name.md` (numbered, kebab-case)
- Research notes: `topic-analysis.md` (kebab-case)
- Images: descriptive-kebab-case.jpg

---

## External Resources

- Google Fonts: Bradley Hand, Apple Chancery (imported in CSS)
- No npm packages
- No CDNs
- All assets local
