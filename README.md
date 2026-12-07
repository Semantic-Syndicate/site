# Semantic Syndicate

A static GitHub Pages site.

## Overview

This is a single-page static site hosted on GitHub Pages. All routes are configured to serve the main `index.html` file.

## Deployment

This site is automatically deployed to GitHub Pages when changes are pushed to the main branch.

The custom domain is `https://semantic-syndicate.org`. The root-level `CNAME` file preserves this domain when GitHub Pages publishes the repository. In the repository's **Settings → Pages**, set the custom domain to `semantic-syndicate.org` and wait for GitHub's DNS check and certificate provisioning to complete before enabling **Enforce HTTPS**.

If the domain is not yet serving the site, check that the Cloudflare DNS records point to GitHub Pages and are set to **DNS only** while GitHub validates DNS and provisions the certificate.

## File Structure

- `index.html` - Main page with Semantic Syndicate header
- `404.html` - Custom 404 page that redirects to index (enables SPA routing)
- `CNAME` - GitHub Pages custom domain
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
