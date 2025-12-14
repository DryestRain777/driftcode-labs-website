# DriftCode Labs - Professional Portfolio Website

A modern, production-ready single-page website for DriftCode Labs - a freelance software and mobile app development company. Built with vanilla HTML5, CSS3, and JavaScript for optimal performance and maintainability.

## 🚀 Features

### Design & User Experience
- **Modern Design**: Dark navy primary (#0f172a) with electric green accents (#00ff9d)
- **Fully Responsive**: Optimized for mobile, tablet, and desktop with tested breakpoints
- **Smooth Animations**: CSS transitions, scroll reveals, and micro-interactions
- **Dark/Light Theme Toggle**: User preference persisted in localStorage with ARIA support
- **Particle Animation**: Canvas-based floating particles in hero section
- **Matrix Code Rain**: Optional toggleable code rain effect (Matrix-style) with Japanese characters

### Interactive Features
- **Testimonial Carousel**: Auto-rotating slider with navigation arrows, dots, and pause on hover
- **Portfolio Modals**: Click-to-expand lightbox showcasing detailed project case studies
- **Floating Label Forms**: Modern contact form with animated labels and real-time validation
- **Scroll Animations**: IntersectionObserver-powered fade-in effects
- **Back-to-Top Button**: Smooth scroll to top with fade-in/out based on scroll position
- **Mobile Navigation**: Hamburger menu with smooth slide-in animation

### Performance & Optimization
- **Lazy Loading**: All portfolio images lazy-loaded for faster initial page load
- **Optimized Images**: Unsplash CDN with quality optimization parameters
- **Minimal Dependencies**: Only Google Fonts external dependency
- **CSS Variables**: Consistent theming with CSS custom properties
- **Will-Change**: Hardware acceleration for smooth animations

### Accessibility (WCAG 2.1 AA)
- **Semantic HTML5**: Proper heading hierarchy and landmark roles
- **ARIA Labels**: Comprehensive ARIA attributes for screen readers
- **Keyboard Navigation**: Full keyboard accessibility for all interactive elements
- **Skip to Content**: Skip navigation link for keyboard users
- **Color Contrast**: Tested contrast ratios meeting WCAG standards
- **Alt Text**: Descriptive alternative text for all images
- **Focus States**: Visible focus indicators for all interactive elements

### SEO & Social
- **Meta Tags**: Complete title, description, keywords, and robots directives
- **Open Graph**: Facebook/LinkedIn sharing with custom title, description, and image
- **Twitter Cards**: Twitter-optimized sharing metadata
- **Semantic Structure**: Proper HTML5 sections for better search engine understanding

## 🛠️ Tech Stack

- **HTML5**: Semantic markup for accessibility
- **CSS3**: 
  - CSS Variables for theming
  - Flexbox & Grid for layout
  - CSS animations and transitions
  - Mobile-first responsive design
- **Vanilla JavaScript**: No frameworks or libraries
  - Theme toggle functionality
  - Mobile menu
  - Smooth scroll
  - Form validation
  - Modal interactions
  - Intersection Observer for scroll animations

## 📁 Project Structure

```
DriftCode Labs Site/
├── index.html          # Complete single-page website
├── logo.png            # Company logo (add your logo here)
├── README.md           # This file
├── LOGO_INSTRUCTIONS.md
└── .github/
    └── copilot-instructions.md
```

## 🎨 Design Guidelines

### Color Palette
- **Background**: `#121212` (Dark primary)
- **Secondary Background**: `#1a1a1a`
- **Card Background**: `#1e1e1e`
- **Primary Accent**: `#00ff9d` (Neon green)
- **Secondary Accent**: `#0abdc6` (Cyan)
- **Text Primary**: `#e0e0e0`
- **Text Secondary**: `#a0a0a0`

### Typography
- **Primary Font**: Inter (Google Fonts)
- **Monospace Font**: JetBrains Mono (for code aesthetic)

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. Clone or download this repository
2. Open `index.html` in your browser, or
3. Use a local server for best results:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npx http-server -p 8000
```

**Using VS Code:**
- Install the "Live Server" extension
- Right-click `index.html` and select "Open with Live Server"

4. Navigate to `http://localhost:8000` in your browser

## 📱 Sections Overview

1. **Hero**: Eye-catching introduction with CTA buttons
2. **About**: Company description with statistics and terminal animation
3. **Services**: 6 service cards highlighting expertise
4. **Portfolio**: 6 project showcases with case study modals
5. **Testimonials**: 4 client testimonials
6. **Contact**: Form with validation (mock submission)
7. **Footer**: Links, social icons, copyright

## ✨ Key Features

### Theme Toggle
- Switch between dark and light modes
- Preference saved in localStorage
- Smooth color transitions

### Mobile Menu
- Responsive hamburger menu
- Smooth slide-in animation
- Auto-closes on link click

### Scroll Animations
- Fade-in effects using Intersection Observer
- Smooth scroll to sections
- Scroll-to-top button

### Contact Form
- Client-side validation
- Email format checking
- Success/error messages
- Form reset on submission

### Portfolio Modals
- Click any project to view details
- Full case study information
- Tech stack, features, and results
- Close with X button, outside click, or ESC key

## 🎯 Customization

### Updating Content

**Company Information**: Edit text in the HTML sections

**Colors**: Modify CSS variables in the `:root` selector:
```css
:root {
    --accent-primary: #00ff9d;
    --accent-secondary: #0abdc6;
    /* Add more custom colors */
}
```

**Portfolio Projects**: Update the `projects` object in the JavaScript section

**Images**: Replace Unsplash URLs with your own images

**Contact Information**: Update footer section with real contact details

## 🔧 Performance Optimization

- Minimal external dependencies (only Google Fonts)
- Optimized images via Unsplash CDN
- CSS and JS embedded for fewer HTTP requests
- Lazy loading for images
- Efficient scroll animations with Intersection Observer

## ♿ Accessibility

- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Alt text for images
- Sufficient color contrast ratios
- Focus states for interactive elements

## 📊 SEO

- Proper meta tags (description, keywords, author)
- Semantic heading hierarchy (h1 → h6)
- Descriptive alt texts
- Clean URL structure with anchors
- Mobile-friendly design

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork, modify, and use this template for your own projects!

## 📧 Contact

For questions or support, visit the contact section on the website.

---

**Built with 💚 by DriftCode Labs**
