# GitHub Pages 404 Troubleshooting Guide

## Quick Fix Steps

### Step 1: Enable GitHub Pages

1. Go to your repository: `https://github.com/m0rp43us/wren-hugo`
2. Click **Settings** (top menu)
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select **GitHub Actions** (NOT "Deploy from a branch")
5. Click **Save**

### Step 2: Check Workflow Status

1. Go to the **Actions** tab in your repository
2. Look for the "Deploy Hugo site to Pages" workflow
3. If it's not running:
   - Go to **Actions** tab
   - Click on "Deploy Hugo site to Pages" workflow
   - Click **Run workflow** button
   - Select **main** branch
   - Click **Run workflow**

### Step 3: Verify Build Success

1. In the **Actions** tab, check if the workflow:
   - ✅ Shows green checkmark = Success
   - ❌ Shows red X = Failed (check logs)

### Step 4: Wait for Deployment

- First deployment can take 5-10 minutes
- Check the **Actions** tab for deployment status
- Once deployed, your site will be at: `https://m0rp43us.github.io/wren-hugo/`

## Common Issues

### Issue: "There isn't a GitHub Pages site here"

**Solution:**
- Make sure you selected **GitHub Actions** as the source (NOT "Deploy from a branch")
- Go to Settings → Pages → Source → Select "GitHub Actions"

### Issue: Workflow Not Running

**Solution:**
1. Go to **Actions** tab
2. Click **Run workflow** manually
3. Make sure you're on the `main` branch

### Issue: Build Failed

**Solution:**
1. Go to **Actions** tab
2. Click on the failed workflow run
3. Check the error logs
4. Common issues:
   - Missing files (make sure all files are committed)
   - Hugo version mismatch (workflow uses 0.125.7)
   - Template errors (check Hugo build locally)

### Issue: Site Still Shows 404 After Deployment

**Solution:**
1. Wait 5-10 minutes (GitHub needs time to propagate)
2. Clear browser cache
3. Try incognito/private browsing mode
4. Check if the URL is correct: `https://m0rp43us.github.io/wren-hugo/`

### Issue: Assets Not Loading

**Solution:**
1. Make sure `baseURL` in `config.yaml` matches your GitHub Pages URL:
   ```yaml
   baseURL: 'https://m0rp43us.github.io/wren-hugo/'
   ```
2. Commit and push the change
3. Wait for workflow to redeploy

## Manual Verification

### Check Local Build

```bash
hugo --minify
```

If this fails, fix the errors before pushing to GitHub.

### Check Workflow File

Make sure `.github/workflows/gh-pages.yml` exists and is committed.

### Check Repository Settings

1. Settings → Pages
2. Source should be: **GitHub Actions**
3. Branch should be: **main** (or whatever your default branch is)

## Still Having Issues?

1. Check GitHub Actions logs for specific errors
2. Verify all files are committed and pushed
3. Make sure you have the latest Hugo version locally
4. Try triggering the workflow manually from Actions tab

## Expected Workflow Steps

When working correctly, the workflow should:
1. ✅ Install Hugo CLI
2. ✅ Install Dart Sass
3. ✅ Checkout code
4. ✅ Setup Pages
5. ✅ Build with Hugo
6. ✅ Upload artifact
7. ✅ Deploy to GitHub Pages

If any step fails, check that step's logs for details.

