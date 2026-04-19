# Twister Solar Living - Website Structure

## Overview
The original single HTML file has been split into separate, interconnected pages for better organization and maintainability.

## File Structure

### Main Pages
1. **index.html** - Home/Landing Page
   - Hero section with main value proposition
   - Featured condo spotlight
   - Team/About section
   - CTA section
   - Footer with links to other pages

2. **catalogue.html** - Condo Catalogue
   - Product listings showcasing available condos
   - Pricing and features for each unit
   - Affordability information
   - Family-friendly financing section

3. **contact.html** - Contact Us Page
   - Contact form (Name, Email, Phone, Message)
   - Contact information (Email & Phone)
   - Location/map information
   - Office locations across regions

4. **privacy-policy.html** - Privacy Policy
   - Legal documentation for data protection
   - Data collection practices
   - Security measures
   - User rights and controls
   - Cookie preferences

### Shared Resources
- **shared-assets.html** - Contains shared Tailwind CSS configuration, fonts, and design tokens (reference file)

## Navigation
All pages feature consistent navigation with links to:
- **index.html** (Home)
- **catalogue.html** (Catalogue)
- **contact.html** (Contact)
- **privacy-policy.html** (Privacy Policy) - linked from footers

Each page highlights its active state in the navigation menu.

## Design System
All pages use:
- **Tailwind CSS** with custom color palette
- **Google Fonts**: Manrope (headlines), Inter (body text)
- **Material Symbols** for icons
- Consistent spacing, typography, and component styling

## Quick Navigation Links

| Page | URL | Purpose |
|------|-----|---------|
| Home | `index.html` | Landing page with company overview |
| Catalogue | `catalogue.html` | Browse solar condo offerings |
| Contact | `contact.html` | Get in touch with the team |
| Privacy | `privacy-policy.html` | Legal/privacy information |

## How to Use
1. Open `index.html` in your browser to start
2. Use navigation menus to move between pages
3. All internal links are properly configured to work together
4. Each page is fully self-contained and can be opened independently

## Notes
- All styles are embedded in each HTML file (Tailwind CSS CDN)
- External images are loaded from Google's CDN
- No dependencies or build process required
- Ready for local development or web hosting
