# 🪑 Furniture Landing Page

A contemporary furniture store landing page showcasing comfortable seating solutions. Built with Tailwind CSS featuring a minimalist design with clean typography.

## 📋 Overview

This project presents a modern furniture brand with emphasis on product quality and comfort. The minimalist aesthetic with elegant typography creates a sophisticated shopping experience.

## ✨ Features

- **Minimalist Design** - Clean, uncluttered layout focusing on products
- **Responsive Product Showcase** - Hero section with product image and details
- **Navigation Bar** - Responsive menu that hides on mobile
- **Call-to-Action Buttons** - Register and Learn More buttons with hover effects
- **Gallery Section** - Multiple product displays in responsive grid
- **Custom Typography** - Playfair Display for elegant headings
- **Color Scheme** - Light background with dark accents
- **Smooth Interactions** - Subtle transitions and hover effects

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom styles with variables
- **Tailwind CSS** - Utility-first CSS framework
- **Google Fonts** - Playfair Display (serif)
- **Responsive Images** - PNG images with transparency

## 🎨 Design System

### Color Scheme
- **Primary Color:** `#363636` (Dark gray/charcoal)
- **Secondary Color:** `#e3e8e4` (Light gray)
- **Accent:** Dark gray for interactive elements
- **Background:** White/light

### Typography
- **Display Font:** "Playfair Display" - For headings
- **Body Font:** System sans-serif

### Responsive Breakpoints
- **Mobile:** < 768px (small screens)
- **Tablet/Desktop:** ≥ 768px (large screens)

## 📐 Layout Structure

### Navigation
- Logo on the left
- Menu items in center (hidden on mobile)
- Register button on right
- Responsive visibility with `hidden md:flex`
- Hover effects on menu items

### Header/Hero Section
- Two-column layout (mobile: stacked, desktop: side-by-side)
- Left: Product description and CTAs
- Right: Circular product image
- Minimum height of full viewport
- Responsive padding

### Key Sections

#### Header Content
- Large heading with multi-line layout
- Description paragraph
- Two action buttons (Register, Learn More)
- Responsive text sizes

#### Product Image
- Circular container
- Background color for visual interest
- Image positioned absolutely within circle
- Hidden on mobile (`hidden md:block`)

#### Projects/Products Gallery
- Grid layout responsive to screen size
- Card components with images
- Title and price information
- Hover effects on cards

## 📱 Responsive Design

### Mobile (< 768px)
- Single column layout
- Full-width content
- Image hidden by default
- Text sizes: text-3xl for h1
- Stacked buttons
- Full padding applied

### Desktop (≥ 768px)
- Two-column layout
- Content on left (w-2/5)
- Image on right (w-3/5)
- Larger text: text-6xl for h1
- Side-by-side layout
- Optimized spacing with ml-24

## 🎯 CSS Key Points

```css
/* Color variables */
--main-color: #e3e8e4;      /* Light background */
--primary-color: #363636;   /* Dark accents */
--main-font: "Playfair Display", serif;

/* Responsive sizes */
text-3xl → md:text-6xl (heading)
w-full → md:w-2/5 (content width)
hidden → md:block (image visibility)
mb-8 → md:mb-0 (margin adjustment)
px-4 (consistent padding)
```

## 🔄 Interactive Elements

### Button Styles
- **Register Button:**
  - Dark background with white text
  - Rounded corners (rounded-full)
  - Smooth transitions

- **Learn More Button:**
  - Transparent with border
  - Border color matches primary color
  - Reverse colors on hover

### Navigation Hover Effects
- Bottom border appears on hover
- Smooth transition animation
- Color change on hover

## 🎓 Responsive Patterns

### Width Management
```html
w-full md:w-2/5     <!-- Full on mobile, 40% on desktop -->
w-full md:w-3/5     <!-- Full on mobile, 60% on desktop -->
hidden md:block      <!-- Hide on mobile, show on desktop -->
```

### Spacing Patterns
```
mb-8 md:mb-0        <!-- Remove margin on desktop -->
ml-0 md:ml-24       <!-- Add left margin on desktop -->
px-4 py-8           <!-- Consistent padding -->
gap-5               <!-- Consistent gap between items -->
```

### Text Responsive
```
text-3xl md:text-6xl    <!-- Scale heading size -->
text-sm md:text-base    <!-- Scale body text -->
w-full md:w-3/10        <!-- Width responsive layout -->
```

## 📂 File Structure

```
furniture/
├── index.html           # Main landing page
├── README.md            # This file
└── images/
    └── daniil-silantev-1P6AnKDw6S8-unsplash-removebg-preview.png  # Product image
```

## 🚀 How to Use

1. Open `index.html` in a web browser
2. Test responsiveness by resizing window
3. Interact with navigation and buttons
4. View products on different screen sizes

## ✅ Responsive Checklist

- ✅ Viewport meta tag present
- ✅ Mobile-first approach implemented
- ✅ Flexible layout with flexbox
- ✅ Responsive text scaling
- ✅ Images scale appropriately
- ✅ Navigation responsive (hidden/shown)
- ✅ Proper padding and margins
- ✅ No horizontal scrolling
- ✅ Touch-friendly buttons
- ✅ Accessible color contrast

## 🐛 Common Issues & Solutions

### Image Not Displaying Circular
- Ensure container has `rounded-full` class
- Image has fixed width and height
- Background color fills the circle

### Navigation Overflow on Mobile
- Menu uses `hidden md:flex` for responsive visibility
- Content area has proper `px-4` padding
- Mobile navigation can be enhanced with hamburger menu

### Product Image Hidden on Mobile
- Image intentionally hidden with `hidden md:block`
- To show on mobile, remove `hidden` class
- Adjust sizing for mobile: `w-48 h-48` instead of `w-96 h-96`

### Text Wrapping Issues
- Max-width constraints prevent overflow
- Line height balanced with font size
- Proper paragraph styling applied

## 🎨 Customization Guide

### Change Primary Colors
```css
--primary-color: #363636;  /* Change dark color */
--main-color: #e3e8e4;     /* Change light color */
```

### Update Product Image
```html
<img src="images/your-image.png" alt="" class="..." />
```

### Modify Navigation Items
```html
<li class="inline"><a href="">Your Item</a></li>
```

### Add More Products
- Copy product card HTML
- Adjust grid columns with `grid-cols-*`
- Update responsive classes

## 📊 Performance Tips

- PNG images are pre-optimized (removebg)
- Minimal custom CSS
- Tailwind utilities reduce CSS size
- No JavaScript dependencies
- Fast loading times

## 🎯 Future Enhancements

- [ ] Add shopping cart functionality
- [ ] Product filter system
- [ ] Customer reviews
- [ ] Product comparison tool
- [ ] Virtual room designer
- [ ] Dark mode toggle
- [ ] Wishlist feature
- [ ] Product search
- [ ] Blog/Design tips section
- [ ] Newsletter signup

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔗 Resources

- [Tailwind CSS Docs](https://tailwindcss.com/)
- [CSS Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Responsive Web Design](https://web.dev/responsive-web-design-basics/)
- [CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Google Fonts](https://fonts.google.com/)

---

**Built with ❤️ as part of my HTML/CSS learning journey**

*Last Updated: November 2024*
