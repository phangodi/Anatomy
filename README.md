# Neuroanatomy Study Guide

A comprehensive study guide for CNS neuroanatomy, covering brainstem structures and all 12 cranial nerves.

## Features

- **Brainstem Structures**: Detailed information on Medulla, Pons, and Midbrain
- **Cranial Nerves**: Complete reference for all 12 cranial nerves
- **Quick Reference**: Summary tables and mnemonics
- **Practice Quiz**: Test your knowledge with interactive quizzes
- **Progress Tracking**: Track completed topics with localStorage

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Netlify Deployment

### Quick Deploy

1. Push your code to GitHub
2. Connect your repository to Netlify
3. Netlify will auto-detect the build settings

### Manual Configuration

Create a `netlify.toml` file in the root directory:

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

### Build Settings

- **Build command**: `npm run build`
- **Publish directory**: `dist`
- **Node version**: 18.x or higher

## Cache Strategy

This app uses aggressive cache-busting to ensure users always get the latest updates:

1. **HTML files**: Never cached (`no-cache, no-store, must-revalidate`)
2. **Assets (JS/CSS)**: Content-hashed filenames + long-term caching
3. **Meta tags**: HTTP cache-control headers in index.html
4. **Vite config**: Automatic hash generation for all assets

## Tech Stack

- **React 19** - UI framework
- **Vite** - Build tool
- **TailwindCSS** - Styling
- **Lucide React** - Icons
- **LocalStorage** - Progress persistence

## License

MIT
