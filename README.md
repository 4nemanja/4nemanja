# [PROJECT_NAME] Website

The official website for [PROJECT_NAME] - [PROJECT_DESCRIPTION].

## 🚀 Quick Start

### Prerequisites
- Node.js (optional, for local development)
- Git
- Vercel CLI (optional)

### Local Development
1. Clone the repository:
   ```bash
   git clone https://github.com/[YOUR_USERNAME]/[REPO_NAME].git
   cd [REPO_NAME]
   ```

2. Open `index.html` in your browser or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. Visit `http://localhost:8000` in your browser

## 📁 Project Structure

```
[PROJECT_NAME]/
├── package.json             # Project configuration
├── vercel.json              # Vercel deployment configuration
├── README.md                # This file
├── index.html               # Main landing page
├── assets/
│   └── icons/               # Favicon and app icons
├── manifest.json            # PWA manifest
├── robots.txt               # SEO robots configuration
├── sitemap.xml              # SEO sitemap
└── CNAME                    # Domain configuration
```

## 🌐 Deployment

### Vercel Deployment
This project is configured for automatic deployment on Vercel:

1. Connect your GitHub repository to Vercel
2. Vercel will automatically detect the static site configuration
3. Each push to the main branch triggers a new deployment
4. Custom domain `www.[YOUR_DOMAIN]` is configured via CNAME file
5. Automatic redirect from `[YOUR_DOMAIN]` to `www.[YOUR_DOMAIN]`

### Manual Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

## 🔧 Configuration

### Domain Setup
- **Primary domain**: `www.[YOUR_DOMAIN]`
- **Redirect**: `[YOUR_DOMAIN]` → `www.[YOUR_DOMAIN]`
- **CNAME file**: Points to `www.[YOUR_DOMAIN]`

### SEO Optimization
- **Meta Tags**: Comprehensive Open Graph and Twitter Card meta tags
- **Sitemap**: XML sitemap for search engine indexing
- **Robots.txt**: Search engine crawling configuration
- **Canonical URLs**: Prevents duplicate content issues

### Performance
- **Caching**: Static assets cached for 1 year
- **Security Headers**: XSS protection, content type options, frame options
- **Preconnect**: DNS prefetching for external domains

### PWA Features
- **Manifest**: Progressive Web App configuration
- **Icons**: Multiple sizes for different devices
- **Theme Color**: Brand color integration

## 🎨 Customization

### Colors
The website uses CSS custom properties for easy theming:
```css
:root {
    --color-primary-bg: #fff;
    --color-secondary-cta: #3c76d7;
    --color-accent: #ade4ff;
    --color-text-dark: #17273f;
    --color-text-light: #fff;
}
```

### Content Updates
- Edit `index.html` for content changes
- Update meta tags in the `<head>` section for SEO
- Modify `sitemap.xml` for new pages
- Update `manifest.json` for PWA changes

## 📱 Favicon & Icons

The project includes comprehensive favicon support:
- `Favicon.png` - Standard favicon and app icons
- Multiple sizes for different devices and platforms

## 🔍 SEO Checklist

- [x] Meta title and description
- [x] Open Graph tags
- [x] Twitter Card tags
- [x] Canonical URL
- [x] XML sitemap
- [x] Robots.txt
- [x] Structured data (schema.org)
- [x] Fast loading times
- [x] Mobile responsive
- [x] SSL certificate (HTTPS)
- [x] WWW redirect configuration

## 🚀 Performance Optimization

- [x] Minified CSS (inline for faster loading)
- [x] Optimized images
- [x] Browser caching
- [x] Gzip compression (Vercel handles)
- [x] CDN delivery (Vercel Edge Network)

## 📞 Support

For questions or issues:
- Create an issue in this repository
- Contact the development team
- Check Vercel deployment logs

## 📄 License

© [YEAR] [PROJECT_NAME]. All rights reserved.
