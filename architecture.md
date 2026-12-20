# Architecture & Design

## Style directions considered
1. **Terminal Noir** (<0.10): near-black surfaces, electric green accents, monospaced details, and terminal motifs.
2. **Editorial Circuit** (<0.10): warm paper tones, cobalt accents, and precise editorial hierarchy.
3. **Solar Synth** (<0.10): deep violet, neon amber, geometric panels, and expressive typography.

## Chosen direction: Terminal Noir with editorial warmth

### Design Movement
Neo-brutalist editorial technology portfolio: assertive typography and raw structural lines softened by careful spacing and high-contrast color.

### Core Principles
- Make the person’s name the primary visual object.
- Contrast raw terminal cues with refined editorial spacing.
- Use asymmetry and edge alignment instead of a generic centered grid.
- Treat details, labels, and metadata as part of the graphic identity.

### Color Philosophy
Charcoal-purple surfaces create focus and technical confidence. Cyan, sampled from the supplied MF / p5.js logo, acts as an ownable signal color for action, links, and moments of energy. Warm white text avoids the harshness of pure white and gives the interface a print-like feel.

### Layout Paradigm
A left-anchored narrative spine with offset content panels, numbered section markers, and a horizontal project rail. Sections alternate between full-width statements and compact information blocks.

### Signature Elements
- Thin cyan rules and corner brackets.
- Monospaced eyebrow labels such as `01 / profile`.
- Oversized name lockup with a small terminal prompt mark.

### Interaction Philosophy
Interactions should feel like controlled focus rather than decoration: links reveal a cyan underline, cards lift slightly, and navigation uses smooth scrolling with clear active emphasis.

### Animation
Use short, purposeful transitions: hero elements rise into place, panel borders ease into view, and hover states move no more than a few pixels. Respect reduced-motion preferences.

### Typography System
Use a geometric sans stack for headlines and body copy, with a system monospace stack for labels, metadata, and code-inspired details. Headlines are oversized and tight; body copy is relaxed with a 1.65 line-height.

### Brand Essence
A focused programmer profile for people who value both technical clarity and visual craft. Personality: precise, inventive, grounded.

### Brand Voice
Headlines are direct and confident. CTAs are active and specific.
- “Build clearly. Ship thoughtfully.”
- “See the work behind the interface.”

### Wordmark & Logo
A supplied `MF / p5.js Creative Developer` logo anchors the brand, paired with a terminal prompt glyph `>_` in metadata contexts.

### Signature Brand Color
Cyan `#20EEE8`, inspired by the supplied logo.

## Implementation architecture
- `index.html`: single-page semantic document and content.
- `styles.css`: design tokens, layout, responsive rules, and motion.
- `script.js`: menu toggle, current-year label, and reveal-on-scroll behavior.
- `public/manus-routes.json`: route manifest for the single home route.
- No backend services or managed data are required.
