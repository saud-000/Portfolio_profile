# Overview

This is a personal portfolio website for Saud Haroon, a frontend developer. The project is a static website built with vanilla HTML, CSS, and JavaScript, designed to showcase professional experience, education, projects, and skills. The site features a modern, responsive design with smooth scrolling navigation and mobile-friendly interactions.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Static Website Structure**: Built using vanilla HTML, CSS, and JavaScript without any frameworks
- **Single Page Application (SPA) Pattern**: All content is contained within a single HTML file with JavaScript-powered navigation between sections
- **Responsive Design**: Mobile-first approach with hamburger menu navigation for smaller screens
- **Smooth Scrolling Navigation**: JavaScript-powered section-based navigation with active link highlighting

## Design System
- **Typography**: Uses Inter font family from Google Fonts for consistent, modern typography
- **Icon System**: Font Awesome 6.0 for scalable vector icons
- **Color Scheme**: Professional blue accent (#3498db) with neutral grays and clean white backgrounds
- **Layout**: CSS Flexbox-based layouts with container-constrained content (max-width: 1200px)

## JavaScript Functionality
- **Mobile Menu Toggle**: Hamburger menu implementation for responsive navigation
- **Scroll-based Navigation**: Active link highlighting based on viewport position
- **Smooth Scrolling**: Enhanced user experience with CSS and JavaScript scroll behavior
- **Event-driven Architecture**: DOM event listeners for user interactions

## Styling Architecture
- **CSS Reset**: Universal box-sizing and margin/padding reset for consistent rendering
- **Fixed Navigation**: Sticky header with glass-morphism effect (backdrop blur)
- **Responsive Breakpoints**: Mobile-optimized navigation and layout adjustments
- **Modern CSS Features**: Uses backdrop-filter, smooth transitions, and modern layout techniques

# External Dependencies

## CDN Resources
- **Google Fonts**: Inter font family (weights: 300, 400, 500, 600, 700)
- **Font Awesome**: Version 6.0.0 for iconography via CDN

## No Backend Dependencies
- **Static Hosting**: Designed for deployment on static hosting platforms
- **No Database**: All content is hardcoded in HTML
- **No Server-side Processing**: Pure client-side functionality
- **No Authentication**: Public portfolio site with no user management

## Browser Compatibility
- **Modern CSS Features**: Requires browsers supporting backdrop-filter and modern flexbox
- **JavaScript ES6+**: Uses modern JavaScript features like const/let and arrow functions
- **Responsive Design**: Works across desktop, tablet, and mobile devices