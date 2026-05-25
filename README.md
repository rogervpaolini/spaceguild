# Space Guild - Interior & Architectural Design Website

## Overview
Space Guild is a sophisticated, fully responsive website for an interior and architectural design firm. The site features the ZenithUI ocean-inspired design theme with deep blue, teal, and white colors, wave-shaped section dividers, and smooth animations.

## File Structure
```
space-guild-deploy/
├── index.html              # Main entry point (all pages included)
├── style.css              # Complete styling with ZenithUI theme
├── script.js              # JavaScript for navigation and interactions
└── README.md              # This file
```

## Features
- **Responsive Design**: Fully optimized for desktop, tablet, and mobile devices
- **ZenithUI Theme**: Ocean-inspired colors (deep blue #0a1f3d, teal #0d9488, white)
- **Wave Dividers**: Smooth SVG wave animations between sections
- **Floating Navigation**: Fixed navigation bar with underline hover animations
- **Pages Included**:
  - Home: Full article on "Structural Planning Considerations Before Starting Interior Upgrades"
  - About: Information about Space Guild's design philosophy
  - Contact: Contact form and business information
  - Privacy Policy: Complete privacy documentation
- **Smooth Animations**: Fade-in effects, scroll animations, and hover effects
- **Form Handling**: Functional contact form with validation
- **Accessibility**: Keyboard navigation and focus management

## Deployment Instructions

### Option 1: Vercel (Recommended)
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Upload this folder or connect your Git repository
4. Select "Other" as the framework
5. Click Deploy

### Option 2: Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click "Add new site" → "Deploy manually"
3. Drag and drop this folder
4. Your site will be live in seconds

### Option 3: GitHub Pages
1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select "Deploy from a branch" → "main" → "/ (root)"
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 4: Traditional Web Hosting
1. Upload all files to your web server's public directory
2. Ensure `index.html` is in the root directory
3. All CSS and JavaScript files will be automatically served

## Technical Details

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance
- Optimized CSS and JavaScript
- Fast load times
- Smooth animations and transitions
- Mobile-first responsive design

### Design Specifications
- **Primary Colors**: Deep Blue (#0a1f3d), Teal (#0d9488)
- **Accent Colors**: Light Teal (#14b8a6), Light Background (#f0f9ff)
- **Typography**: Segoe UI, system fonts
- **Spacing**: Consistent 20px base unit
- **Border Radius**: 8-12px for modern look

### Key Features
- Single-page application with smooth scrolling
- No backend required (client-side only)
- All navigation is smooth and animated
- Contact form with frontend validation
- Scroll-to-top button for easy navigation
- Mobile-responsive hamburger menu

## Content

### Homepage Article
The homepage features a comprehensive article on "Structural Planning Considerations Before Starting Interior Upgrades" with the Molecule Designs hyperlink integrated in the second paragraph.

### Contact Form
The contact form includes:
- Full Name (required)
- Email Address (required, with validation)
- Phone Number (optional)
- Message (required)
- Form validation and success notifications

## Customization

To customize the website:
1. Edit `index.html` for content changes
2. Modify `style.css` for color and design adjustments
3. Update `script.js` for functionality changes

### Color Customization
Edit the CSS variables in `style.css`:
```css
:root {
    --primary-dark: #0a1f3d;
    --primary-blue: #1a4d7a;
    --secondary-teal: #0d9488;
    --accent-teal: #14b8a6;
    /* ... other colors ... */
}
```

## Support
For questions about this website, contact: hello@spaceguild.com

---
Generated: May 2026
Version: 1.0.0
ZenithUI Theme - Ocean-Inspired Design
