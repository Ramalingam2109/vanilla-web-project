# ☕ Coffee Shop Landing Page

A premium coffee shop landing page with an atmospheric design and storytelling approach. Built with Tailwind CSS featuring dark theme with golden accents.

## 📋 Overview

This project showcases a high-end coffee shop brand with a focus on ambiance and customer experience. The dark theme with golden accents creates a premium, sophisticated feel perfect for a specialty coffee business.

## ✨ Features

- **Full-Height Hero Section** - Atmospheric background image with overlay text
- **Dark Theme Design** - Professional dark aesthetic with golden accents
- **Responsive Navigation** - Hidden on mobile, visible on desktop
- **Story Section** - About the coffee shop with accompanying imagery
- **Product Showcase** - Coffee menu and product gallery
- **Smooth Typography** - Custom fonts for elegant presentation
- **Image Integration** - High-quality background images
- **Elegant Animations** - Subtle transitions and hover effects

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom styles and variables
- **Tailwind CSS** - Utility-first CSS framework
- **Google Fonts** - Playfair Display (serif) and system fonts
- **Background Images** - Atmospheric visual design

## 🎨 Design System

### Color Scheme
- **Primary Color:** `#deab5f` (Golden)
- **Secondary Color:** `#312e2e` (Dark brown/black)
- **Background:** `bg-gray-950` (Very dark)
- **Text:** White for contrast

### Typography
- **Display Font:** "Playfair Display SC" - For headings and hero text
- **Body Font:** System sans-serif with elegant spacing

### Responsive Breakpoints
- **Mobile:** < 768px (small screens)
- **Tablet/Desktop:** ≥ 768px (large screens)

## 📐 Layout Structure

### Navigation
- Logo on the left
- Menu items hidden on mobile
- Visible horizontally on desktop (md and above)
- Links with elegant hover effects (bottom border)
- Fixed white text on dark background

### Hero Section
- Full-height viewport (min-h-screen)
- Background image with cover positioning
- Centered text overlay with custom positioning
- Dual heading design:
  - "START YOUR DAY" (top)
  - "WITH OUR COFFEE" (bottom)
- Prominent call-to-action button

### Story Section
- Two-column layout (md and above)
- Single column on mobile
- Image container with flexible sizing
- Text content with decorative line element
- Full viewport height (min-h-screen)

### Gallery Section
- Grid layout for coffee products
- Responsive card design
- Hover effects on products

## 📱 Responsive Design

### Mobile (< 768px)
- Single column layout throughout
- Navigation hidden by default
- Full-width content
- Stacked image and text
- Reduced text sizes (text-4xl)
- Image sizing: 256x256px
- No gap between sections on mobile

### Desktop (≥ 768px)
- Two-column layouts where appropriate
- Navigation fully visible
- Side-by-side image and content
- Larger text sizes (text-6xl)
- Image sizing: 384x384px (96x96 in Tailwind)
- Proper spacing between sections

## 🎯 Key Components

### Hero Background Image
```html
<section style="background-image: url('images/pexels-nao-triponez-129207.jpg');">
```

### Navigation Links
```html
<a href="" class="no-underline text-white hover:border-b-2 transition">
```

### Product Cards
- Image container with background image
- Title and description
- Price and rating
- Hover scaling effects

### Decorative Line
```html
<span class="hidden md:block w-24 h-0.5 bg-white -mr-32 transform translateX(-120px);"></span>
```

## 🔄 Interactive Elements

### Hover Effects
- **Navigation Links:** Bottom border appears on hover
- **Product Cards:** Scale up (transform) with shadow increase
- **Buttons:** Background color changes

### Transitions
- Smooth 300ms transitions on all interactive elements
- Color transitions on links and buttons
- Transform animations on products

## 🎓 Responsive Patterns Used

### Background Images
- `bg-cover` - Covers the entire container
- `bg-center` - Positions image in center
- `bg-fixed` - Creates parallax effect (optional)

### Flexbox Layouts
- `flex flex-wrap justify-around items-center` - Flexible spacing
- Wraps on smaller screens
- Maintains alignment

### Media Queries (Tailwind)
```
hidden → md:flex (show on desktop)
text-4xl → md:text-6xl (larger on desktop)
w-64 → md:w-96 (larger on desktop)
mt-[15%] (custom margin top)
```

## 📂 File Structure

```
coffee/
├── index.html           # Main landing page
├── README.md            # This file
└── images/
    ├── pexels-nao-triponez-129207.jpg           # Hero background
    ├── pexels-chitokan-2183027-removebg-preview.png  # Story image
    └── [coffee product images]                   # Product images
```

## 🚀 How to Use

1. Open `index.html` in a web browser
2. Resize browser window to see responsive behavior
3. Interact with navigation hover effects
4. Experience the full-screen hero section

## ✅ Responsive Checklist

- ✅ Viewport meta tag included
- ✅ Mobile-first design approach
- ✅ Flexible layout with flexbox
- ✅ Responsive typography (text scaling)
- ✅ Responsive images (background-image with sizing)
- ✅ Responsive navigation (hidden/shown based on screen)
- ✅ Proper spacing adjustments
- ✅ No horizontal scrolling
- ✅ Touch-friendly interactive elements
- ✅ Readable font sizes

## 🐛 Common Responsive Issues & Fixes

### Images Not Loading
- Check image paths are relative to HTML location
- Ensure images exist in `/images` folder
- Use correct file extensions (.jpg, .png, etc.)

### Text Overflow on Mobile
- Tailwind handles this with responsive classes
- Content area has proper px-4 padding
- Max-width constraints prevent text overflow

### Navigation Wrapping
- Navigation items use `hidden md:flex`
- Mobile users see collapsed menu placeholder
- Proper viewport meta tag ensures mobile rendering

### Image Sizing Issues
- Use responsive sizes: `w-64 h-64 md:w-96 md:h-96`
- Aspect ratios maintained with proper sizing
- Background images use `bg-cover` for consistency

## 🎨 Customization Guide

### Change Color Scheme
```css
--main-color: #deab5f;      /* Change to your color */
--primary-color: #312e2e;   /* Change to your accent */
```

### Update Hero Text
```html
<h1 class="absolute top-28 text-4xl md:text-6xl">YOUR TEXT HERE</h1>
```

### Add New Sections
- Copy existing section pattern
- Apply same responsive classes
- Maintain color consistency

## 📊 Performance Considerations

- Background images are externally hosted
- Minimize large image sizes
- Use image compression tools
- Lazy load images below fold
- CDN for Tailwind CSS

## 🎯 Future Enhancements

- [ ] Add menu items gallery
- [ ] Online ordering system
- [ ] Customer testimonials section
- [ ] Blog/coffee articles
- [ ] Contact form
- [ ] Dark/light mode toggle
- [ ] Map integration
- [ ] Social media links
- [ ] Newsletter signup
- [ ] Coffee subscription feature

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Tablet browsers

## 🔗 Resources

- [Tailwind CSS Documentation](https://tailwindcss.com/)
- [Google Fonts](https://fonts.google.com/)
- [CSS Background Images](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Web Design Patterns](https://responsivedesign.is/)

---

**Built with ❤️ as part of my HTML/CSS learning journey**

*Last Updated: November 2024*
