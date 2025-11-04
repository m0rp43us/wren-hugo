# GitHub Pages Deployment Guide

## Quick Start

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/wren-hugo.git
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository → Settings → Pages
   - Under "Source", select "GitHub Actions"
   - The workflow will automatically deploy on every push to `main`

3. **Update baseURL in `config.yaml`:**
   
   If your repository is `yourusername/wren-hugo`:
   ```yaml
   baseURL: 'https://yourusername.github.io/wren-hugo/'
   ```
   
   If using a custom domain:
   ```yaml
   baseURL: 'https://yourdomain.com/'
   ```

4. **Your site will be live at:**
   - `https://yourusername.github.io/wren-hugo/` (default)
   - Or your custom domain if configured

## How It Works

The `.github/workflows/gh-pages.yml` workflow:
- Automatically builds your Hugo site on every push to `main`
- Deploys the built site to GitHub Pages
- Uses Hugo Extended version for full feature support
- Minifies output for optimal performance

## Troubleshooting

- **Site not updating?** Check GitHub Actions tab for build errors
- **404 errors?** Make sure baseURL in config.yaml matches your GitHub Pages URL
- **Build failing?** Check that all required files are committed

## Custom Domain

To use a custom domain:
1. Add your domain to GitHub Pages settings
2. Update `baseURL` in `config.yaml` to your domain
3. Commit and push the changes
