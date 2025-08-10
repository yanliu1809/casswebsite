# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a clone of the CASS (Chinese Australian Services Society) website from https://cass.org.au/home/. It's a static website built with HTML, CSS, and JavaScript that replicates the original design and functionality.

## Development Commands

Since this is a static website, no build process is required. Simply open `index.html` in a browser:

```bash
open index.html
```

## Architecture & Structure

- `index.html` - Main HTML structure with semantic markup
- `styles.css` - Complete CSS with responsive design and animations  
- `script.js` - JavaScript for interactivity, animations, and mobile menu
- `README.md` - Project documentation

## Design System

- **Primary Color**: #7EBEC5 (blue-green)
- **Secondary Color**: #5a9ea5 (darker blue-green)
- **Font**: Open Sans (Google Fonts)
- **Layout**: CSS Grid and Flexbox for responsive design
- **Animations**: Intersection Observer API for scroll animations

## Key Features

- Multilingual language selector (5 languages)
- Mobile-responsive navigation with hamburger menu
- Smooth scroll navigation between sections
- Scroll-triggered animations for service cards
- Accessibility features (keyboard navigation, focus indicators)
- Contact information and social media integration

## Content Sections

1. Header with logo, language selector, and contact phone
2. Navigation menu (7 main categories)
3. Hero section with welcome message
4. Services grid (8 service categories)
5. Cultural Services (Chinese School & Academy of Arts)
6. Upcoming Events section
7. Healthy Family Resources
8. Footer with contact info and social links

## Important Notes

- Website uses the original CASS logo from their CDN
- All content matches the original CASS website structure
- Responsive design works on mobile, tablet, and desktop
- No external dependencies except Google Fonts and the logo image