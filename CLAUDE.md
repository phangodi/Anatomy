# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# NETLIFY DEPLOYMENT INSTRUCTIONS

## IMPORTANT: Create netlify.toml file

**You must create a file named `netlify.toml` in the root directory with the following content:**

```toml
[build]
  command = "npm run build"
  publish = "dist"

# Cache-busting headers - force revalidation on every request
[[headers]]
  for = "/*"
  [headers.values]
    Cache-Control = "no-cache, no-store, must-revalidate"
    Pragma = "no-cache"
    Expires = "0"

# Allow hashed assets (JS/CSS with content hashes) to be cached
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

# HTML files should never be cached
[[headers]]
  for = "/*.html"
  [headers.values]
    Cache-Control = "no-cache, no-store, must-revalidate"
    Pragma = "no-cache"
    Expires = "0"

# Redirect rules for SPA
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## Deployment Steps

1. **Create netlify.toml** (copy content above)
2. **Test build locally**:
   ```bash
   npm run build
   npm run preview
   ```
3. **Push to GitHub**:
   ```bash
   git add .
   git commit -m "Ready for Netlify deployment"
   git push origin main
   ```
4. **Deploy on Netlify**:
   - Go to netlify.com
   - Import from GitHub
   - Build command: `npm run build`
   - Publish directory: `dist`

## Cache Strategy

This app uses **aggressive cache-busting** to ensure users always get the latest updates:

- ✅ HTML files: Never cached
- ✅ Assets (JS/CSS): Content-hashed filenames + long-term caching
- ✅ Meta tags: HTTP cache-control in index.html
- ✅ Vite config: Automatic hash generation

## Verify Deployment

After deployment, check cache headers:
```bash
curl -I https://your-site.netlify.app
```

Should return:
```
Cache-Control: no-cache, no-store, must-revalidate
```

## Project Overview

A React-based interactive neuroanatomy study guide focused on brainstem structures and cranial nerves. Built with Vite, React 19, and Tailwind CSS. The app features progress tracking via localStorage, quiz functionality, and comprehensive reference materials.

## Development Commands

```bash
# Start development server (default: http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## Code Architecture

### Entry Points
- `index.html` - Root HTML file
- `src/main.jsx` - React app entry point
- `src/App.jsx` - Main application component (~600 lines, contains all UI components)

### Data Structure
Educational content is stored in **root-level data files** (not in src/):
- `brainstem-data.jsx` - Brainstem structures, nuclei, and tracts organized by sections (medulla, pons, midbrain)
- `cranial_nerves_complete.jsx` - Cranial nerves CN I-XII with nuclei, exit points, and functions
- `quick_ref.jsx` - Exports `quickRefData` (reference tables) and `quizData` (quiz questions)

Each data file exports a structured object with:
```javascript
{
  title: string,
  sections: [{
    id: string,
    title: string,
    description?: string,
    content: JSX | string  // Can be React components or markdown-style strings
  }]
}
```

### Component Architecture
All components are defined in `src/App.jsx` in this order:
1. **ProgressContext** - Context provider for tracking completed items via localStorage
2. **NeuroanatomyApp** - Root component with tab navigation state
3. **Header** - Top navigation bar with Brain icon
4. **Navigation** - Tab navigation (Dashboard, Brainstem, Cranial Nerves, Quick Reference, Quiz)
5. **SearchBar** - Global search input
6. **Content** - Router component that renders based on activeTab
7. **Dashboard** - Progress overview with module cards
8. **ModuleView** - Displays section content with completion checkboxes
9. **QuickReference** - Renders markdown tables from quickRefData
10. **Quiz** - Interactive quiz mode with question/answer cards

### State Management
- Progress tracking uses React Context (`ProgressContext`) backed by localStorage key `'neuro-progress'`
- Main state in `NeuroanatomyApp`: `activeTab`, `searchTerm`, `menuOpen`
- Progress state: `{ [id: string]: boolean }` mapping section IDs to completion status

### Styling
- Tailwind CSS for all styling (configured in `tailwind.config.js`)
- Custom PostCSS config in `postcss.config.js`
- Gradient backgrounds: `from-blue-50 to-indigo-100`
- Color scheme: Blue/indigo primary colors with gray accents

### Module System
The `MODULES` object in App.jsx maps module IDs to data:
```javascript
const MODULES = {
  brainstem: brainstemData,
  cranialNerves: cranialNervesData
};
```

## Important Notes

- **Components are NOT separate files** - All UI components live in `App.jsx`. Do not create separate component files in `src/components/` unless refactoring the architecture.
- **Data files are in root** - Content files (`brainstem-data.jsx`, `cranial_nerves_complete.jsx`, `quick_ref.jsx`) are at project root, imported with relative paths like `'../brainstem-data.jsx'`
- **No TypeScript** - Project uses JavaScript with JSX
- **React 19** - Uses latest React with new concurrent features
- **Empty directories** - `src/components/` and `src/context/` exist but are currently unused
- **ESLint rule** - `no-unused-vars` configured to ignore uppercase/underscore variables: `varsIgnorePattern: '^[A-Z_]'`
