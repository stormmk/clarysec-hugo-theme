# Clarysec Hugo Theme

A professional, modern Hugo theme designed specifically for cybersecurity compliance content. Clean, responsive design with a focus on readability and SEO optimization.

![Clarysec Hugo Theme](https://img.shields.io/badge/Hugo-Theme-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Hugo Version](https://img.shields.io/badge/Hugo-%3E%3D0.41.0-blue.svg)

## Features

- 🎨 **Modern Design**: Clean, professional design with Clarysec branding
- 📱 **Fully Responsive**: Optimized for all device sizes
- ⚡ **Fast Performance**: Lightweight and optimized for speed
- 🔍 **SEO Optimized**: Built-in SEO best practices and structured data
- 🏷️ **Taxonomy Support**: Categories and tags with dedicated pages
- 📄 **Multiple Layouts**: Blog posts, pages, and archive layouts
- 🎯 **Call-to-Actions**: Strategic CTAs for lead generation
- 🌟 **Featured Posts**: Highlight important content
- 📊 **Analytics Ready**: Google Analytics and other tracking support
- 🎨 **Tailwind CSS**: Utility-first CSS framework for easy customization

## Quick Start

### 1. Install Hugo

Make sure you have Hugo installed (extended version recommended):

```bash
# macOS
brew install hugo

# Windows (using Chocolatey)
choco install hugo-extended

# Linux (using Snap)
snap install hugo
```

### 2. Create a New Site

```bash
hugo new site my-blog
cd my-blog
```

### 3. Install the Theme

```bash
# As a Git submodule (recommended)
git submodule add https://github.com/clarysec/clarysec-hugo-theme.git themes/clarysec

# Or clone directly
git clone https://github.com/clarysec/clarysec-hugo-theme.git themes/clarysec
```

### 4. Configure Your Site

Copy the example configuration:

```bash
cp themes/clarysec/exampleSite/hugo.toml .
```

Edit `hugo.toml` to customize your site settings:

```toml
baseURL = "https://yourdomain.com"
languageCode = "en-us"
title = "Your Blog Title"
theme = "clarysec"

[params]
  description = "Your site description"
  author = "Your Name"
```

### 5. Create Content

```bash
# Create your first post
hugo new posts/my-first-post.md

# Start the development server
hugo server -D
```

Visit `http://localhost:1313` to see your site.

## Configuration

### Site Parameters

```toml
[params]
  description = "Site description for SEO"
  tagline = "Your tagline"
  author = "Default author name"
  default_image = "/images/og-default.jpg"
  
  # Social media links
  [params.social]
    twitter = "https://twitter.com/username"
    linkedin = "https://linkedin.com/company/username"
    github = "https://github.com/username"
```

### Navigation Menu

```toml
[menu]
  [[menu.main]]
    identifier = "home"
    name = "Home"
    url = "/"
    weight = 10
  
  [[menu.main]]
    identifier = "blog"
    name = "Blog"
    url = "/posts/"
    weight = 20
```

### Content Types

The theme supports several content types:

#### Blog Posts (`content/posts/`)

```yaml
---
title: "Your Post Title"
date: 2024-01-15T09:00:00Z
draft: false
description: "SEO meta description"
featured_image: "/images/post-image.jpg"
author: "Author Name"
categories: 
  - "Category Name"
tags: 
  - "Tag 1"
  - "Tag 2"
readTime: 5
featured: true
---
```

#### Pages (`content/`)

```yaml
---
title: "Page Title"
date: 2024-01-01T12:00:00Z
draft: false
description: "Page description"
---
```

## Customization

### Colors and Branding

The theme uses Tailwind CSS with custom color palette defined in `static/css/main.css`. Key colors:

- Primary: Sky blue (#0284c7)
- Secondary: Slate gray (#64748b)
- Background: Light gray (#f8fafc)

### Typography

The theme uses Inter font family for clean, professional typography. Font weights available:
- Regular (400)
- Medium (500)
- Semibold (600)
- Bold (700)
- Extrabold (800)

### Layout Customization

Override any layout by copying the file from `themes/clarysec/layouts/` to your site's `layouts/` directory and modifying it.

### Custom CSS

Add custom styles in `static/css/custom.css`:

```css
/* Your custom styles */
.my-custom-class {
  color: #custom-color;
}
```

## Content Guidelines

### Writing Style

- Use clear, professional language
- Focus on practical, actionable advice
- Include code examples where relevant
- Structure content with proper headings

### Image Optimization

- Use descriptive alt text for accessibility
- Optimize images for web (WebP format recommended)
- Include featured images for social sharing

### SEO Best Practices

- Write compelling meta descriptions (under 160 characters)
- Use relevant keywords naturally
- Structure content with proper heading hierarchy
- Include internal and external links

## Deployment

### Static Hosting (Recommended)

```bash
# Build the site
hugo --minify

# Deploy the public/ directory to your hosting provider
```

Popular hosting options:
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront

### Server Configuration

For better performance, configure your server with:
- Gzip compression
- Proper caching headers
- HTTPS/SSL certificate

## Development

### Local Development

```bash
# Start development server with drafts
hugo server -D --navigateToChanged

# Build for production
hugo --minify
```

### Theme Development

```bash
# Clone the theme repository
git clone https://github.com/clarysec/clarysec-hugo-theme.git
cd clarysec-hugo-theme

# Make your changes and test
hugo server --source exampleSite --themesDir ../.. --theme clarysec
```

## Support

### Documentation

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

### Community

- Create an issue for bug reports
- Submit feature requests
- Contribute improvements via pull requests

### Professional Support

For custom development or consulting:
- Contact: [support@clarysec.com](mailto:support@clarysec.com)
- Website: [https://clarysec.com](https://clarysec.com)

## License

This theme is released under the MIT License. See [LICENSE](LICENSE) for details.

## Credits

- Built with [Hugo](https://gohugo.io/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Icons from [Lucide](https://lucide.dev/)
- Fonts from [Google Fonts](https://fonts.google.com/)

---

Created with ❤️ by the Clarysec team.