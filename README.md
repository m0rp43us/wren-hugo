# wren-hugo - Hugo Blog Template

A beautiful, responsive blog template converted from static HTML to Hugo static site generator. This template maintains all the original design and functionality while providing the power and flexibility of Hugo.

## Features

- 🎨 Beautiful, modern design
- 📱 Fully responsive
- 🚀 Fast static site generation
- 📝 Markdown-based content
- 🏷️ Tag and category support
- 🔍 SEO-friendly
- 📊 Reading time calculation
- 🎯 Featured posts
- 📱 Mobile navigation
- 🎨 Customizable through config

## Prerequisites

Before you begin, ensure you have met the following requirements:

* [Hugo](https://gohugo.io/installation/) (extended version recommended) must be installed on your operating system
* [Git](https://git-scm.com/downloads) must be installed

## Installation

### 1. Install Hugo

**Linux:**
```bash
sudo apt-get install hugo
# or
sudo snap install hugo
```

**macOS:**
```bash
brew install hugo
```

**Windows:**
Download from [Hugo releases](https://github.com/gohugoio/hugo/releases)

### 2. Verify Installation

```bash
hugo version
```

You should see Hugo version information. Make sure you have Hugo Extended if you plan to use SCSS/SASS.

### 3. Clone or Navigate to the Project

If you're already in the project directory, you're good to go. Otherwise:

```bash
git clone <your-repo-url>
cd wren
```

## Usage

### Development Server

Start the Hugo development server:

```bash
hugo server
```

The site will be available at `http://localhost:1313`

To enable draft posts and see future-dated posts:

```bash
hugo server -D
```

### Create a New Post

Use Hugo's archetype to create a new post:

```bash
hugo new posts/my-new-post.md
```

This will create a new post in `content/posts/` with front matter already filled in.

### Build the Site

Generate the static site:

```bash
hugo
```

The generated site will be in the `public/` directory.

### Build for Production

```bash
hugo --minify
```

This creates an optimized production build.

## Project Structure

```
wren/
├── archetypes/          # Content templates
│   └── default.md      # Default post template
├── content/            # Your content
│   └── posts/          # Blog posts
├── layouts/            # Template files
│   ├── _default/      # Default templates
│   │   ├── baseof.html # Base template
│   │   ├── index.html  # Homepage
│   │   ├── list.html   # List pages
│   │   └── single.html # Single post
│   └── partials/       # Reusable components
│       ├── header.html
│       ├── footer.html
│       ├── popular-posts.html
│       ├── comments.html
│       └── instagram.html
├── static/             # Static assets
│   └── assets/        # CSS, JS, images
├── config.yaml        # Hugo configuration
└── README-HUGO.md    # This file
```

## Configuration

Edit `config.yaml` to customize your site:

### Site Information

```yaml
baseURL: 'https://yourdomain.com'
title: 'Your Blog Title'
languageCode: 'en-us'
```

### Author Information

```yaml
params:
  author:
    name: "Your Name"
    email: "your@email.com"
    bio: "Your bio here"
```

### Hero Section

Customize the hero section in `config.yaml`:

```yaml
params:
  hero:
    subtitle: "Hello Everyone!"
    title: "I'm Your Name"
    text: "Your hero text"
    image: "/assets/images/hero-banner.png"
```

### Topics/Categories

Add or modify topics in `config.yaml`:

```yaml
params:
  topics:
    - name: "Design"
      image: "/assets/images/topic-1.png"
      count: 10
```

### Tags

Customize popular tags:

```yaml
params:
  tags:
    - name: "Travel"
      image: "/assets/images/tag1.png"
```

## Creating Posts

### Post Front Matter

Each post should have front matter at the top:

```yaml
---
title: "Your Post Title"
date: 2024-01-15
draft: false
description: "Post description for SEO"
image: "/assets/images/your-image.png"
category: "Design"
tags:
  - "Design"
  - "Travel"
author:
  name: "Author Name"
  image: "/assets/images/author-1.png"
featured: true
popular: false
---
```

### Post Content

Write your posts in Markdown:

```markdown
## Introduction

Your content here.

### Subsection

More content.

- List item 1
- List item 2
```

## Customization

### Changing Colors

Edit `static/assets/css/style.css` to customize colors. The CSS uses CSS variables defined in `:root`.

### Modifying Layouts

Edit files in `layouts/` to change the structure:
- `layouts/_default/baseof.html` - Base template
- `layouts/_default/index.html` - Homepage
- `layouts/_default/single.html` - Single post page
- `layouts/_default/list.html` - List pages

### Adding New Sections

Create new partials in `layouts/partials/` and include them in your templates:

```html
{{ partial "my-section.html" . }}
```

## Deployment

### GitHub Pages (Recommended)

This repository includes a GitHub Actions workflow that automatically builds and deploys your site to GitHub Pages.

#### Setup Instructions:

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/wren-hugo.git
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Navigate to **Settings** → **Pages**
   - Under **Source**, select **GitHub Actions**
   - The workflow will automatically deploy on every push to `main` branch

3. **Update baseURL (Optional):**
   - If your site is at `https://yourusername.github.io/wren-hugo/`, update `config.yaml`:
     ```yaml
     baseURL: 'https://yourusername.github.io/wren-hugo/'
     ```
   - If using a custom domain, update it to your domain

4. **Your site will be live at:**
   - `https://yourusername.github.io/wren-hugo/` (if repository name is `wren-hugo`)
   - Or your custom domain if configured

#### Manual Deployment (Alternative):

If you prefer manual deployment:

1. Build the site:
```bash
hugo
```

2. Push the `public/` directory to your `gh-pages` branch.

### Netlify

1. Connect your repository to Netlify
2. Set build command: `hugo`
3. Set publish directory: `public`
4. Deploy!

### Vercel

1. Import your repository
2. Set framework preset to Hugo
3. Deploy!

### Other Platforms

Hugo generates static files, so you can deploy to any static hosting service:
- AWS S3 + CloudFront
- Google Cloud Storage
- Azure Static Web Apps
- Any web server

## Troubleshooting

### Images Not Showing

- Ensure images are in `static/assets/images/`
- Use paths starting with `/assets/` in your content
- Check that paths use `relURL` in templates

### Styles Not Loading

- Verify CSS file is in `static/assets/css/`
- Check that the path in `baseof.html` is correct
- Clear browser cache

### Posts Not Appearing

- Check that `draft: false` in front matter
- Ensure date is not in the future (unless using `-D` flag)
- Verify posts are in `content/posts/` directory

## Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Hugo Themes](https://themes.gohugo.io/)
- [Markdown Guide](https://www.markdownguide.org/)

## License

[Original License](LICENSE)

## Credits

- Original template by [codewithsadee](https://github.com/codewithsadee)
- Converted to Hugo template

## Support

For issues related to:
- Hugo: Check [Hugo documentation](https://gohugo.io/documentation/)
- Template conversion: Open an issue in this repository

---

Happy blogging with Hugo! 🚀

