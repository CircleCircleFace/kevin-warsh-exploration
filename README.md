# Kevin Warsh Deep-Dive Project

## Project Overview

**Title:** Kevin Warsh Deep-Dive Profile
**Created:** January 31, 2026
**Last Updated:** February 1, 2026
**Status:** Phase 2 Complete - Multi-page Structure Ready

**Purpose:**
Create a comprehensive, research-backed, dynamically presented webpage profiling Kevin Warsh, Trump's nominee for Federal Reserve Chairman, with full traceability and code reusability.

---

## Directory Structure

```
kevin-warsh-deep-dig/
├── index.html                      # NEW: Homepage with photo gallery
├── pages/                          # NEW: Section pages
│   ├── resume.html              # Personal resume
│   ├── personality.html          # Personality exploration (enhanced)
│   ├── policy.html              # Policy tendencies (enhanced)
│   ├── trump-interactions.html    # Trump interactions
│   └── anecdotes.html          # Notable anecdotes
├── codes/                           # NEW: All code and backup
│   ├── retro-theme.css          # Core retro film aesthetics
│   ├── index-original.html      # Backup of single-page version
│   └── [future modules]       # Additional CSS/JS modules
├── references/                       # Research documentation
│   ├── bibliography-chicago-author-date.txt
│   ├── web-references.md
│   ├── warsh-testimony-2007.pdf
│   ├── ref-001-wikipedia.md
│   ├── ref-002-fed-history.md
│   └── [additional ref files]
├── research notes/                   # Research methodology and findings
│   ├── session-notes.md
│   ├── personality-analysis-enhanced.md
│   ├── policy-analysis-enhanced.md
│   └── [future notes]
├── photo gallery/                   # Image sources and metadata
│   ├── image-sources.md
│   ├── images/                    # [To be populated]
│   └── [captions/metadata]
├── Plan/                           # Project planning
│   ├── project-plan.md
│   └── [future plans]
├── .sisyphus/                       # Original working files
│   ├── drafts/
│   └── plans/
└── README.md                       # This file
```

---

## Key Features

### 1. Multi-Page Architecture
- Homepage with scrolling photo gallery
- Separate pages for each section
- Consistent navigation across all pages
- Smooth transitions and retro aesthetic

### 2. Floating Background Effect
- Semi-transparent background images (10-30% opacity)
- Fixed position, content scrolls independently
- Enhanced transparency on section pages
- Parallax scrolling effect (optional JavaScript)

### 3. Research Traceability
- Complete bibliography in Chicago author-date format
- Individual source files with detailed metadata
- Session notes documenting methodology
- Evidence-based assertions throughout content

### 4. Enhanced Content
- Personality analysis with reasoning and evidence
- Policy evolution documented with quotes
- Supporting anecdotes for each assertion
- Multiple source verification

---

## How to Use

### Viewing the Website
1. Open `index.html` in a web browser
2. Navigate using top navigation bar
3. Scroll homepage photo gallery
4. Click section links to explore detailed content
5. Use back-to-home links on section pages

### Modifying Content
1. **Text Content:**
   - Edit HTML files in `pages/` directory
   - All content is static HTML
   - No build process required

2. **Styling:**
   - Edit `codes/retro-theme.css`
   - CSS variables defined at top for easy color changes
   - Media queries for responsive design

3. **Images:**
   - Replace placeholder URLs in `index.html`
   - Add images to `photo gallery/images/` directory
   - Update `photo gallery/image-sources.md` with metadata

4. **Research:**
   - Add new sources to `references/`
   - Update `bibliography-chicago-author-date.txt`
   - Document methodology in `research notes/`

---

## Design Specifications

### Color Palette (Retro American Film)
```css
--sepia-warm: #8B7355;
--sepia-brown: #704214;
--sepia-cream: #FFF8DC;
--sepia-gold: #DAA520;
--aged-cream: #F5E6D3;
```

### Typography
- **Primary:** Bradley Hand/ Apple Chancery
- **Secondary:** Times New Roman
- **Inspiration:** Federal Reserve and White House websites

### Aesthetic Goals
- Warm, sepia-toned vintage appearance
- Film grain overlay effect
- Professional, documentary-style presentation
- High contrast for readability

---

## Research Methodology

### Source Selection Hierarchy
1. **Primary Sources:** Federal Reserve, FRASER, official government
2. **Secondary Sources:** Reuters, AP, major news outlets
3. **Tertiary Sources:** Wikipedia, commentary, opinion pieces

### Verification Process
1. Cross-reference facts across 3+ sources
2. Prioritize primary sources for dates and official positions
3. Document contradictory information transparently
4. Note unverified claims as "requires further research"

### Documentation Standard
- All assertions require source citations
- Direct quotes in blockquotes with attribution
- Summaries cite original sources
- Chicago author-date format in bibliography

---

## Research Traceability Guide

### How to Trace Any Claim

1. **Identify the claim:**
   - Example: "Warsh resigned over QE disagreement"

2. **Find source in content:**
   - Check section pages for source citations
   - Look for [Source: X] references

3. **Locate detailed documentation:**
   - Go to `references/` directory
   - Find corresponding `ref-XXX.md` file
   - Review URL, access date, content used

4. **Verify with original source:**
   - Follow URL in reference file
   - Check original source directly
   - Cross-verify with other sources

5. **Trace research process:**
   - Review `research notes/session-notes.md`
   - See when and how information was gathered
   - Understand methodology and reasoning

### Source-Content Mapping

| Content Claim | Source File | Original URL | Access Date |
|--------------|-------------|--------------|--------------|
| Born April 13, 1970 | ref-001-wikipedia.md | Wikipedia URL | Feb 1, 2026 |
| Fed youngest governor | ref-002-fed-history.md | Fed History URL | Feb 1, 2026 |
| "Inflation is a choice" | web-references.md | WSJ URL | Feb 1, 2026 |

---

## Code Reusability

### Modular Architecture

#### 1. CSS Variables (Easy Theming)
```css
:root {
    --sepia-warm: #8B7355;
    --sepia-gold: #DAA520;
    /* Easy to change entire color scheme */
}
```

#### 2. Component-Based Classes
- `.floating-bg` - Background effect (reusable)
- `.section-link` - Section navigation (reusable)
- `.gallery-item` - Photo cards (reusable)
- `.timeline-item` - Timeline entries (reusable)

#### 3. Separate Concerns
- **Styling:** `codes/retro-theme.css`
- **Structure:** Individual HTML pages
- **Functionality:** Optional JavaScript modules
- **Assets:** `photo gallery/images/` and `references/`

### Reusing for New Projects

1. **Copy `codes/retro-theme.css`**
   - Modify color variables for new theme
   - Keep all layout and effect classes

2. **Adapt HTML structure:**
   - Copy `pages/resume.html` as template
   - Modify content for new person/topic
   - Keep navigation links updated

3. **Reuse research documentation system:**
   - Copy `references/` directory structure
   - Adapt citation format as needed
   - Maintain traceability standards

### JavaScript Modules (Optional)

#### Background Rotation (`index.html`):
```javascript
// Easily adapt for different image sets
const backgroundImages = [
    'image1.jpg',
    'image2.jpg',
    // Add more images
];
```

#### Parallax Effect (`pages/*.html`):
```javascript
// Remove if not needed, keep for smooth effect
const floatingBg = document.getElementById('floatingBg');
```

---

## Future Enhancements

### Phase 3: Advanced Research (Week 2-3)
- [ ] Download FOMC transcripts (2006-2011)
- [ ] Access Congressional testimony records
- [ ] Locate academic publications
- [ ] FCIC interview analysis
- [ ] Video interview transcriptions

### Phase 4: Interactive Features (Week 4)
- [ ] Timeline visualization
- [ ] Policy comparison chart
- [ ] Interactive quote cards
- [ ] Source hover links throughout
- [ ] Print-friendly version
- [ ] Search functionality

### Phase 5: Deployment (Week 5)
- [ ] Test on hosting platform (Vercel/Netlify)
- [ ] Domain configuration
- [ ] SEO optimization
- [ ] Accessibility audit
- [ ] Performance optimization

---

## Image Acquisition Plan

### Current Status
- `photo gallery/image-sources.md`: 12 sources documented
- Placeholder images: 8 placeholders in use
- Public domain sources: Wikimedia Commons (1 source confirmed)
- Private sources: Getty Images (163 photos, subscription required)

### Action Items
- [ ] Download Wikimedia Commons Fed portrait
- [ ] Contact Federal Reserve Public Affairs for official photos
- [ ] Investigate academic library access for Getty
- [ ] Capture screenshots from YouTube videos
- [ ] Create original illustrations as fallback

### Image Usage Guidelines
1. **Copyright Compliance:**
   - Use public domain (Federal Reserve) for main images
   - Credit photographers when required
   - Provide attribution for non-public sources

2. **Technical Optimization:**
   - Compress images (WebP preferred)
   - Use responsive images (multiple sizes)
   - Lazy loading for performance

3. **Aesthetic Consistency:**
   - Apply sepia filter (CSS)
   - Maintain consistent aspect ratios
   - Use vintage-style cropping/framing

---

## Contributing Guidelines

### Adding New Research
1. **Create reference file:** `references/ref-XXX.md`
2. **Update bibliography:** Add to `bibliography-chicago-author-date.txt`
3. **Document session:** Update `research notes/session-notes.md`
4. **Update content:** Add to relevant section page
5. **Cite sources:** Use Chicago author-date format

### Code Contributions
1. **Maintain CSS structure:**
   - Use existing classes when possible
   - Add new classes to `retro-theme.css`
   - Document new features in README

2. **Follow naming conventions:**
   - CSS: `filename.css`
   - HTML: `page-name.html`
   - JS: `feature-name.js`

3. **Test responsiveness:**
   - Mobile (< 480px)
   - Tablet (480-768px)
   - Desktop (> 768px)

---

## Troubleshooting

### Common Issues

**Issue: Images not loading**
- Check image URLs are correct
- Verify files exist in directory
- Check browser console for errors

**Issue: Background effect not working**
- Verify CSS file is linked
- Check z-index values (bg: -1, content: 1+)
- Test in different browsers

**Issue: Styling inconsistencies**
- Clear browser cache
- Verify retro-theme.css is loaded
- Check CSS specificity issues

**Issue: Research gaps**
- Review `research notes/` for limitations
- Check `references/` for missing sources
- Document assumptions transparently

---

## Technical Requirements

### Minimum Requirements
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server required (static HTML)
- JavaScript optional (works without)

### Recommended
- Text editor for HTML editing (VS Code, Sublime)
- Image editor for photos (Photoshop, GIMP)
- Browser with developer tools

### Deployment Options
1. **GitHub Pages:** Free, automatic HTTPS
2. **Netlify:** Drag-and-drop deployment
3. **Vercel:** Git-based deployment
4. **Local:** Simple HTTP server

---

## Credits and Acknowledgments

**Research Assistant:** Sisyphus
**Research Date:** February 1, 2026
**Design Inspired By:** Once Upon a Time in America (film aesthetic)
**Typography Inspired By:** Federal Reserve and White House websites

**Special Thanks:**
- Federal Reserve History Project
- FRASER St. Louis Fed archive
- Multiple news organizations for coverage

---

## License

This project and its code is open for reuse and modification. Research citations follow fair use principles for educational purposes.

---

## Contact and Support

For questions about:
- **Research methodology:** Review `research notes/`
- **Source verification:** Check `references/` directory
- **Code implementation:** Review inline CSS comments
- **Project structure:** See "Directory Structure" above

---

**Last Updated:** February 1, 2026
**Version:** 2.0
**Next Review:** After Phase 3 completion
