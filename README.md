# Semantic Syndicate

A static GitHub Pages site.

## Overview

This is a single-page static site hosted on GitHub Pages. All routes are configured to serve the main `index.html` file.

## Deployment

This site is automatically deployed to GitHub Pages when changes are pushed to the main branch.

The site will be available at: `https://<username>.github.io/site` (or your custom domain if configured)

## File Structure

- `index.html` - Main page with Semantic Syndicate header
- `404.html` - Custom 404 page that redirects to index (enables SPA routing)
- `README.md` - This file

## Local Development

To view the site locally, simply open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (with http-server)
npx http-server
```

Then navigate to `http://localhost:8000`
