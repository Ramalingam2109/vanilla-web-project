# 👕 Clothes Landing Page

A modern e-commerce landing page for a clothing brand featuring a hoodie collection. Built with Tailwind CSS with responsive design and smooth animations.

## 📋 Overview

This project is a sleek product showcase landing page designed for an online clothing store. It demonstrates modern web design principles with a focus on product presentation and user experience.

## ✨ Features

- **Responsive Header Section** - Hero section with product image and call-to-action
- **Custom Design System** - Uses CSS variables for consistent theming
- **Interactive Buttons** - Hover effects on "Shop Now" and discount buttons
- **Smooth Transitions** - Animated effects on user interactions
- **Mobile-Optimized** - Fully responsive design from mobile to desktop
- **Google Fonts Integration** - Custom typography (Playfair Display SC, Roboto)
- **Product Showcase** - Large circular image with shadow effects

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom styles with variables
- **Tailwind CSS** - Utility-first CSS framework
- **Google Fonts** - Playfair Display SC (serif) and Roboto (sans-serif)

## 🎨 Design System

### Color Scheme
- **Primary Color:** `#239b7e` (Teal green)
- **Typography:** Professional and modern

### Typography
- **Primary Font:** "Roboto" - For body text
- **Display Font:** "Playfair Display SC" - For headings

### Responsive Breakpoints
- **Mobile:** < 768px (small screens)
- **Tablet/Desktop:** ≥ 768px (large screens)

## 📐 Layout Structure

### Navigation
- Logo on the left
- Hamburger menu placeholder on the right (mobile responsive)
- Uses Tailwind flexbox for alignment

### Header Section
- **Content Container:** Text and buttons
- **Image Container:** Circular product image with shadow
- Responsive layout using flexbox wrap
- Minimum height of 90vh for full viewport coverage

### Key Sections
1. **Navigation** - Fixed header with logo and menu
2. **Header/Hero** - Main product showcase with description
3. **Buttons** - "Shop Now" and "50% OFF" CTAs with hover effects

## 📱 Responsive Design

### Mobile (< 768px)
- Single column layout
- Navigation stack vertically
- Reduced text sizes (text-4xl for h1)
- Image appears below text content
- Smaller padding and margins
- Full-width buttons

### Desktop (≥ 768px)
- Two-column layout with content and image side-by-side
- Larger text sizes (text-6xl for h1)
- Image positioned to the right
- Horizontal margins applied
- Better spacing and padding

## 🎯 CSS Key Points

```css
/* Color variables */
--main-color: #239b7e;
--main-font: "Playfair Display SC", serif;
--primary-font: "Roboto", sans-serif;

/* Responsive sizes */
text-4xl → md:text-6xl (heading)
w-64 h-64 → md:w-96 md:h-96 (image)
px-4 → md:px-0 (padding)
ml-8 → md:ml-20 (margin)
```

## 🔄 Interactive Elements

### Button Hover Effects
- **Shop Now:** Reverses colors on hover (white background, teal text)
- **50% OFF:** Dark background appears on hover

### Transitions
- Smooth 500ms transitions on all interactive elements
- `transition-all duration-500` applied to buttons

## 📂 File Structure

```
clothes/
├── index.html           # Main landing page
├── README.md            # This file
└── images/
    └── oswaldo-ibanez-1NPUmTaiMeg-unsplash.jpg  # Product image
```

## 🚀 How to Use

1. Open `index.html` in a web browser
2. View on different screen sizes to see responsive design
3. Interact with buttons to see hover effects
4. Image loads from the images folder

## ✅ Responsive Checklist

- ✅ Mobile first approach
- ✅ Flexible layout with flexbox
- ✅ Responsive images (min-h[90vh], circular design)
- ✅ Responsive typography (text scaling)
- ✅ Responsive spacing (padding/margin changes)
- ✅ Touch-friendly buttons
- ✅ No horizontal scrolling on mobile
- ✅ Readable font sizes on all devices

## 🎓 Learning Points

### What I Learned
1. **Flexbox Layout** - Creating responsive layouts with flex-wrap
2. **CSS Variables** - Using :root for consistent theming
3. **Responsive Typography** - Scaling text for different screen sizes
4. **Hover States** - Interactive button feedback
5. **Image Optimization** - Circular images with shadows
6. **Mobile-First Design** - Progressive enhancement for larger screens

### Best Practices Applied
- Semantic HTML structure
- Consistent spacing system
- Accessible color contrasts
- Clean, maintainable CSS
- Google Fonts for performance
- Inline styles for dynamic values (minimal)

## 🔧 Customization

To customize this project:

### Change Colors
Modify the CSS variables in the `<style>` tag:
```css
--main-color: #239b7e; /* Change primary color */
```

### Change Images
Replace the image path in:
```html
<div style="background-image: url('images/your-image.jpg');"></div>
```

### Modify Text
Update any text content in HTML tags

### Adjust Sizes
Use Tailwind classes or modify inline styles:
```html
w-64 h-64 → w-80 h-80 (larger image)
text-4xl md:text-6xl → text-3xl md:text-7xl (different sizes)
```

## 🐛 Known Issues & Fixes

### Image Not Loading
- Ensure image path is correct: `images/oswaldo-ibanez-1NPUmTaiMeg-unsplash.jpg`
- Use relative path from HTML file location

### Responsive Issues
- Clear browser cache (Ctrl+Shift+Delete)
- Check viewport meta tag is present
- Test in mobile device emulator

## 📊 Performance Tips

- Images are background-image (lazy loaded)
- Minimal custom CSS
- Tailwind classes are pre-built
- No JavaScript overhead
- Fast loading with CDN-hosted Tailwind

## 🎯 Future Enhancements

- [ ] Add product gallery/carousel
- [ ] Implement shopping cart functionality
- [ ] Add product filters
- [ ] Customer reviews section
- [ ] Dark mode toggle
- [ ] Image lazy loading optimization
- [ ] Add animations on scroll
- [ ] Product detail page

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔗 Resources

- [Tailwind CSS Docs](https://tailwindcss.com/)
- [Google Fonts](https://fonts.google.com/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Responsive Design](https://web.dev/responsive-web-design-basics/)

---

**Built with ❤️ as part of my HTML/CSS learning journey**

*Last Updated: November 2024*
