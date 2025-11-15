# AGENTS.md

## Project Overview
This is a simple Counter web application that allows users to increment and decrement a numerical value through an interactive interface.

## Recent Changes

### Initial Commit (2024-05-16)
- **Commit**: deb4ea3905b2b7806dfaa0578bc60bee8abf5f72
- **Author**: BankuBa (paaekow04@gmail.com)
- **Date**: May 16, 2024

#### Features Implemented
- Basic counter functionality with increase/decrease buttons
- Responsive design with mobile and desktop layouts
- Einstein-themed background images
- Modern UI with gradient buttons and hover effects

## Project Structure

### HTML (index.html)
- Simple counter interface with title and numeric display
- Two action buttons: INCREASE and DECREASE
- Responsive meta viewport configuration

### JavaScript (code.js)
- Counter state management with a `count` variable
- `changeCount(num)` function to handle increment/decrement operations
- DOM manipulation to update the displayed count

### CSS (style.css)
- Roboto font integration from Google Fonts
- Full viewport centered layout
- Desktop background: `albert-einstein-pictures-1920-x-1080-d6gf5vedqy3fk5d8.jpg`
- Mobile background: `mobile_Einstein.jpg` (activated at screen width ≤ 900px)
- Gradient button styling with hover animations
- Responsive design with semi-transparent container overlay on mobile

## Technical Details

### Technologies Used
- HTML5
- Vanilla JavaScript
- CSS3 with custom properties and media queries
- Google Fonts (Roboto)

### Key Features
- **Counter Logic**: Simple increment/decrement by 1
- **Responsive Design**: Adapts layout and background for mobile devices
- **Visual Effects**: 
  - Gradient backgrounds on buttons
  - Scale transform on button hover
  - Smooth transitions (0.5s)
  - Semi-transparent overlay on mobile for better readability

### Browser Compatibility
- Modern browsers with ES6 support
- Responsive design works on screens 900px and below

---

*Last updated: 2025-11-15*
*Generated via Continue CLI agent*
