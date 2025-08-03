# AK Caterers Website

A modern, responsive website for AK Caterers based on the Cookifi.com design. This website showcases your catering services with a professional look and user-friendly interface.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Contact Form**: Integrated contact form that sends inquiries via WhatsApp
- **Package Pricing**: Interactive package cards with price calculation
- **Image Gallery**: Showcase of recent events and food items
- **Mobile Menu**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Enhanced user experience with smooth navigation

## Files Structure

```
ak/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── README.md           # This file
└── Images/             # All your catering images
    ├── imgi_2_slide1-1.jpg
    ├── imgi_9_veg-menu-370x200.jpg
    ├── imgi_25_veg-menu.jpg
    └── ... (other images)
```

## How to Use

1. **Open the Website**: Double-click on `index.html` to open it in your web browser
2. **Test All Features**: 
   - Navigate through different sections
   - Try the contact form
   - Click on package cards to see price calculations
   - Test mobile responsiveness by resizing the browser window

## Customization Guide

### Contact Information
Update the following in `index.html`:
- Phone number: `+91 95353 07239`
- Email: `akcaterers2023@gmail.com`
- Address: `Devanahalli, Karnataka 562110`

### Package Prices
Modify prices in `script.js` around line 80:
```javascript
const basePrices = {
    'vegetarian': 300,
    'non-vegetarian': 500,
    'premium': 1500,
    'luxury': 3000
};
```

### Images
Replace the existing images with your own:
- Hero image: `imgi_2_slide1-1.jpg`
- Package images: `imgi_9_veg-menu-370x200.jpg`, `imgi_25_veg-menu.jpg`, etc.
- Gallery images: `imgi_8_photo-1-370x200.jpg`, `imgi_24_photo-1.jpg`, etc.

### Colors
The website uses a green color scheme. To change colors, modify these values in `styles.css`:
- Primary green: `#2e7d32`
- Dark green: `#1b5e20`
- Light background: `#f8f9fa`

## Features Explained

### 1. Contact Form
- When users submit the form, it automatically opens WhatsApp with a pre-filled message
- Includes all form details for easy communication
- Form validation ensures all required fields are filled

### 2. Package Price Calculator
- Click on any package card to calculate prices
- Automatically applies discounts for larger groups:
  - 25+ guests: 5% discount
  - 50+ guests: 10% discount
  - 100+ guests: 15% discount

### 3. Mobile Responsive
- Hamburger menu for mobile devices
- Responsive grid layouts
- Optimized images for different screen sizes

### 4. Smooth Animations
- Fade-in effects when scrolling
- Hover effects on cards and buttons
- Smooth transitions throughout the site

## Deployment Options

### Option 1: Local Hosting
Simply upload all files to your web hosting provider's public_html folder.

### Option 2: GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Enable GitHub Pages in repository settings
4. Your site will be available at `https://yourusername.github.io/repositoryname`

### Option 3: Netlify (Free)
1. Go to netlify.com
2. Drag and drop your website folder
3. Get a free subdomain or connect your custom domain

## SEO Optimization

The website includes:
- Proper meta tags
- Semantic HTML structure
- Alt text for images
- Fast loading times
- Mobile-friendly design

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Support

If you need help with:
- Customizing the design
- Adding new features
- Deploying the website
- Troubleshooting issues

Contact your web developer or refer to the code comments for guidance.

## Business Information

**AK Caterers**
- **Tagline**: Service with a Smile
- **Location**: Devanahalli, Karnataka 562110
- **Service Area**: Devanahalli to Chikkaballapura
- **Phone**: +91 95353 07239
- **Email**: akcaterers2023@gmail.com
- **Experience**: 5+ years in catering
- **Specialty**: Traditional hand-ground masalas

## Services Offered

- Birthday Celebrations
- Weddings
- Corporate Events
- House Parties
- Baby Showers
- Anniversary Celebrations
- Office Parties
- Religious Functions

## Cuisines

- North Indian
- Chinese
- Continental

## Packages

- **Vegetarian**: Starting from ₹300 per person
- **Non-Vegetarian**: Starting from ₹500 per person
- **Premium**: Starting from ₹1500 per person
- **Luxury**: Starting from ₹3000 per person

All packages include:
- On-site cooking
- Professional staff
- Decoration services
- Traditional hand-ground masalas 