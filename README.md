# TechLaunch Landing Page

A modern, responsive landing page built with HTML5 and CSS3, featuring Flexbox and CSS Grid layouts.

## 📋 Project Overview

This project implements a complete landing page for "TechLaunch" - a fictional web development platform. The page is structured with semantic HTML5 and styled using modern CSS techniques including Flexbox and CSS Grid.

## 🎯 Tasks Completed

### ✅ TODO 1: Fixed Navbar with Flexbox
- **Implementation:** Flexbox with `display: flex`, `justify-content: space-between`, `align-items: center`
- **Features:** Fixed position at top, glass-morphism effect with backdrop blur, smooth hover transitions
- **Structure:** Logo on the left, navigation links on the right

### ✅ TODO 2: Hero Section (Flexbox Centered)
- **Implementation:** `display: flex`, `justify-content: center`, `align-items: center`, `min-height: 100vh`
- **Features:** Full viewport height, gradient background, centered content, call-to-action buttons
- **Responsive:** Clamp() function for fluid typography

### ✅ TODO 3: Features Section (CSS Grid 3-Column)
- **Implementation:** `display: grid`, `grid-template-columns: repeat(3, 1fr)`, `gap: 25px`
- **Features:** Three equal-width columns, hover animations with translateY, card shadows
- **Icons:** Unicode symbols for visual appeal (⚡ Lightning, 🔒 Security, 🚀 Rocket)

### ✅ TODO 4: Testimonials (Flexbox Row)
- **Implementation:** `display: flex`, `gap: 20px`, `flex-wrap: wrap`, `justify-content: center`
- **Features:** Flexible cards with avatar images, author details, hover effects
- **Layout:** Responsive flex items that wrap on smaller screens

### ✅ TODO 5: Footer (CSS Grid 3-Column)
- **Implementation:** `display: grid`, `grid-template-columns: repeat(3, 1fr)`, `gap: 30px`
- **Columns:** Quick Links, About Us, Connect (Social Media)
- **Includes:** Copyright section with top border separator


## 🚀 Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Modern styling techniques
  - **Flexbox** - For navbar, hero section, and testimonials
  - **CSS Grid** - For features section and footer layout
  - **CSS Variables** - Custom properties for consistent theming
  - **CSS Animations** - Smooth hover transitions
  - **Backdrop Filter** - Glass morphism effect on navbar
  - **Clamp()** - Fluid responsive typography

## 🎨 Design Features

- **Color Scheme:** Clean white/blue palette with dark footer
- **Typography:** System font stack for optimal performance
- **Shadows:** Layered box-shadows for depth
- **Responsive:** Mobile-first adjustments at 768px and 550px breakpoints
- **Accessibility:** Semantic HTML, proper alt text, smooth scrolling
- **Interactions:** Hover effects on cards, buttons, and links

## 📱 Responsive Breakpoints

| Breakpoint | Layout Changes |
|------------|---------------|
| 768px      | Features grid adapts, footer changes to 2 columns |
| 550px      | Testimonials stack vertically, footer becomes single column |

## 🔧 Setup & Usage

1. **Clone or download** the project files
2. **Open `index.html`** in any modern web browser
3. **No build tools required** - Pure HTML/CSS implementation
4. **To modify styles**, edit the `landing.css` file

## 📂 CSS Structure

```css
landing.css
├── Global Reset & Variables
├── Navbar (Flexbox)
├── Hero Section (Flexbox)
├── Features Grid (CSS Grid)
├── Testimonials (Flexbox)
├── Footer (CSS Grid)
└── Responsive Media Queries
