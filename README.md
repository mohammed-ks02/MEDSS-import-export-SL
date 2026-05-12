# MED SS IMPORT & EXPORT - Official Website

A professional, multilingual website for **MED SS IMPORT & EXPORT**, a Spanish fresh produce export company connecting Spanish agricultural excellence with global markets.

![MED SS IMPORT & EXPORT Logo](./logo.webp)

## 🌐 Live Demo

Visit the live site: [https://mohammed-ks02.github.io/MEDSS-import-export-SL/](https://mohammed-ks02.github.io/MEDSS-import-export-SL/)

## ✨ Features

### 1. **Multilingual Support (i18n)**
- **Three Languages**: English (EN), Spanish (ES), and French (FR)
- **Automatic Language Detection**: Detects and sets user's preferred language
- **Persistent Language Selection**: Remembers user preference via localStorage and cookies
- **Real-time Translation Switching**: Instant language changes without page reload
- **Translation Files**: Located in `/locales/` directory
  - `/locales/en/translation.json` - English translations
  - `/locales/es/translation.json` - Spanish translations
  - `/locales/fr/translation.json` - French translations

### 2. **Responsive Design**
- **Mobile-First Approach**: Optimized for all device sizes
- **Desktop Navigation**: Full navigation menu for larger screens
- **Mobile Menu**: Collapsible hamburger menu for mobile devices
- **Adaptive Layout**: Flexible grid system that adjusts to screen size

### 3. **SEO Optimization**
- **Meta Tags**: Comprehensive SEO meta tags for search engines
- **Open Graph Integration**: Social media sharing optimization
- **Twitter Cards**: Enhanced Twitter sharing preview
- **Structured Data (Schema.org)**: Organization schema for better search visibility
- **Canonical URLs**: Proper canonical URL implementation
- **Sitemap**: Auto-generated sitemap files (`sitemap-index.xml`, `sitemap-0.xml`)

### 4. **Performance Features**
- **Font Preloading**: Critical fonts preloaded for faster rendering
- **Optimized Assets**: WebP image format for reduced file sizes
- **Minified CSS/JS**: Production-ready optimized assets in `/_astro/` directory
- **Lazy Loading**: Efficient resource loading strategies

### 5. **Navigation & Pages**
The website includes four main sections:

| Page | Path | Description |
|------|------|-------------|
| **Home** | `/` or `/index.html` | Landing page with hero section, statistics, and company overview |
| **Products** | `/products/` | Product catalog showcasing fruits, vegetables, and operations |
| **About Us** | `/about/` | Company story, mission, values, and commitment |
| **Contact** | `/contact/` | Contact information, addresses, and communication channels |

### 6. **Company Information**
- **Headquarters**: Sevilla, Spain (Calle Puerto 17 B, 41020)
- **Warehouse**: Barcelona, Spain (Longitudinal 5 Nº 83, Mercabarna, 08040)
- **Contact**: 
  - Phone: +34 667 91 80 18
  - Commercial: +34 624 18 32 01
  - Email: info.medssimport@gmail.com

### 7. **Automated Deployment**
- **GitHub Actions**: Automated CI/CD pipeline
- **GitHub Pages Hosting**: Deployed to GitHub Pages
- **Build Process**: Uses Astro framework with npm package manager
- **Node Version**: Node.js 20

## 📁 Project Structure

```
/workspace/
├── index.html                    # Home page (main landing)
├── about/
│   └── index.html                # About Us page
├── products/
│   └── index.html                # Products catalog page
├── contact/
│   └── index.html                # Contact information page
├── locales/                      # Translation files
│   ├── en/
│   │   └── translation.json      # English translations
│   ├── es/
│   │   └── translation.json      # Spanish translations
│   └── fr/
│       └── translation.json      # French translations
├── _astro/                       # Built assets (CSS, JS)
│   ├── *.css                     # Compiled stylesheets
│   └── *.js                      # Compiled JavaScript
├── .github/
│   └── workflows/
│       └── deploy.yml            # GitHub Actions deployment config
├── .astro/                       # Astro framework configuration
│   ├── settings.json
│   └── types.d.ts
├── .env                          # Environment variables
├── logo.webp                     # Company logo
├── *.webp                        # Product and content images
├── VID-*.mp4                     # Video content
├── sitemap-index.xml             # Main sitemap index
├── sitemap-0.xml                 # Sitemap for pages
└── README.md                     # This file
```

## 🛠️ Technology Stack

- **Framework**: Astro (Static Site Generator)
- **Styling**: Tailwind CSS
- **JavaScript**: Vanilla JS with custom i18n implementation
- **Hosting**: GitHub Pages
- **CI/CD**: GitHub Actions
- **Image Format**: WebP (optimized web images)

## 🚀 Deployment

The site uses automated deployment via GitHub Actions:

1. **Trigger**: Push to `master` branch or manual workflow dispatch
2. **Build Process**:
   - Checkout repository
   - Install dependencies with npm
   - Build with Astro (Node.js 20)
3. **Deploy**: Automatically deploys to GitHub Pages

### Configuration Files

- **`.github/workflows/deploy.yml`**: Deployment workflow configuration
- **`.env`**: Environment variables including:
  - `PUBLIC_SITE_URL`: Site URL configuration
  - `PUBLIC_SANITY_PROJECT_ID`: Sanity CMS project ID
  - `PUBLIC_SANITY_DATASET`: Sanity dataset name

## 📊 Key Statistics Displayed

- **Countries Served**: Global market reach
- **Years Experience**: Industry expertise
- **On-Time Delivery**: Reliability metric

## 🎨 Design Features

- **Color Scheme**: Green tones representing freshness and agriculture
- **Animations**: Subtle icon animations (jumping/floating effects)
- **Typography**: Inter font family for clean, modern readability
- **Icons**: Custom SVG icons with gradient backgrounds
- **Shadows**: Consistent shadow system for depth

## 📝 Adding New Translations

To add new translations or modify existing ones:

1. Navigate to `/locales/[language]/translation.json`
2. Add or modify key-value pairs
3. Use the keys in HTML with `data-i18n="key_name"` attribute

Example:
```json
{
  "new_feature": "Your translation text"
}
```

```html
<span data-i18n="new_feature"></span>
```

## 🔧 Environment Variables

Configure in `.env` file:

```env
PUBLIC_SITE_URL=http://localhost:4321
PUBLIC_SANITY_PROJECT_ID=your_project_id
PUBLIC_SANITY_DATASET=production
```

## 📞 Contact Information

For business inquiries:
- **Email**: info.medssimport@gmail.com
- **Phone**: +34 667 91 80 18
- **Commercial**: +34 624 18 32 01

## 📄 License

© 2025 MED SS IMPORT & EXPORT. All rights reserved.

---

**Built with ❤️ for Spanish Fresh Produce Export**
