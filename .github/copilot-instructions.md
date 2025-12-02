# Space Travel Website - AI Coding Agent Instructions

## Project Overview
A **Frontend Mentor challenge**: multi-page space tourism website built with vanilla HTML, CSS, and JavaScript. No framework dependencies. The project uses a centralized `data.json` file to store all content data that can be dynamically loaded into pages.

## Architecture & Data Flow

### Page Structure
- **Navigation hub**: Each page contains navigation bar linking to:
  - `index.html` - Home (00)
  - `destination-*.html` - Four destination pages (01): moon, mars, europa, titan
  - `crew-*.html` - Four crew member pages (02): commander, pilot, specialist, engineer
  - `technology-*.html` - Three technology pages (03): vehicle, spaceport, capsule

### Data Organization (`data.json`)
Single source of truth containing three arrays:
- **destinations**: 4 objects with name, images (png/webp), description, distance, travel time
- **crew**: 4 objects with name, images, role, bio
- **technology**: 3 objects with name, images (portrait/landscape), description

**Key pattern**: Pages follow a naming convention matching their data:
- `destination-moon.html` ↔ destinations[0] (name: "Moon")
- `crew-commander.html` ↔ crew[0] (role: "Commander")
- `technology-vehicle.html` ↔ technology[0] (name: "Launch vehicle")

### Asset Organization (`/assets`)
```
assets/
  crew/           → crew member images (portrait PNGs/WebPs)
  destination/    → planet/moon images
  home/           → home page background assets
  shared/         → nav and layout components
  technology/     → tech images (portrait + landscape variants)
```

## Critical Patterns

### Image Handling
- **Dual format support**: All images provided in both PNG and WebP for performance
- **Responsive variants**: Technology images have portrait (mobile) and landscape (desktop) versions
- **Data structure**: Images referenced as object with format keys: `{"png": "...", "webp": "..."}`

### Responsive Design
- Mobile-first approach (based on README guidance)
- Three distinct layouts: mobile, tablet, desktop
- Technology images specifically differ: landscape on desktop, portrait on mobile

### Naming Conventions
- Kebab-case for file names: `crew-commander.html`, `destination-europa.html`
- Data keys use camelCase or specific field names: `travelTime`, `Avg. distance`
- Role/position data uses proper capitalization: "Commander", "Pilot", "Mission Specialist"

## Developer Workflow

### No Build Step
This is a **static site** with no build process, bundler, or dev server. Development is file-based:
- Serve files directly (VS Code Live Server extension recommended)
- Changes take effect on page refresh
- All logic is vanilla JavaScript loaded in `<head>` or before `</body>`

### File Navigation
When modifying content:
1. Update `data.json` (source of truth)
2. Create/update corresponding HTML file or add JavaScript to load from JSON
3. Ensure naming convention matches: `destination-moon.html` for "Moon" destination

## Important Considerations

- **No external dependencies**: Pure HTML/CSS/JavaScript only
- **Performance focus**: WebP support and optimized assets provided
- **Navigation consistency**: Every page includes the same 4-item navigation (00-03)
- **Test across devices**: Three breakpoints minimum (mobile/tablet/desktop)
- **Images are embedded paths**: All `./assets/` references must be relative to project root

## Common Tasks

**Adding a page**: Follow naming convention, include navigation, reference data.json
**Styling**: Build reusable CSS classes following design system from provided Figma/Sketch
**Dynamic content**: Use data.json structure to populate pages with JavaScript if modernizing
**Image optimization**: Already done; use provided WebP with PNG fallback
