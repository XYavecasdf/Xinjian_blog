# GitHub Pages Setup Instructions

This repository is configured to deploy a Jekyll blog to `https://xyavecasdf.github.io`.

## 🚀 Deployment

Once this PR is merged to the `main` branch, the blog will be automatically deployed via GitHub Actions.

## ⚙️ GitHub Pages Configuration

After merging this PR, ensure GitHub Pages is configured correctly:

1. Go to repository Settings → Pages
2. Under "Build and deployment":
   - **Source**: Select "GitHub Actions"
3. The site will be available at: `https://xyavecasdf.github.io`

## 📝 Adding New Blog Posts

To add a new blog post:

1. Create a new file in the `_posts/` directory
2. Name it following this pattern: `YYYY-MM-DD-title-of-post.md`
3. Add front matter at the top:

```markdown
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD HH:MM:SS +0000
categories: category1 category2
---

Your content here...
```

## 🛠️ Local Development

To preview the blog locally:

```bash
# Install dependencies (first time only)
bundle install

# Start the Jekyll server
bundle exec jekyll serve

# Or with live reload
bundle exec jekyll serve --livereload
```

Then open `http://localhost:4000` in your browser.

## 📁 Project Structure

```
.
├── _config.yml           # Site configuration
├── _posts/               # Blog posts
│   └── YYYY-MM-DD-*.md  # Post files
├── _site/                # Generated site (not committed)
├── about.md              # About page
├── index.md              # Home page
├── Gemfile               # Ruby dependencies
└── .github/
    └── workflows/
        └── jekyll.yml    # Deployment workflow
```

## 🎨 Customization

### Theme
The site uses the default "minima" theme. To customize:

1. Edit `_config.yml` to change site settings
2. Create custom layouts in `_layouts/`
3. Add custom CSS in `assets/css/`

### Site Information
Edit `_config.yml` to update:
- Site title and description
- Author information
- Social media links (if added)

## 📚 Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Minima Theme](https://github.com/jekyll/minima)

## ✅ Verification

After deployment, verify:
- Site is accessible at `https://xyavecasdf.github.io`
- All posts appear on the homepage
- Navigation works correctly
- RSS feed is available at `/feed.xml`
