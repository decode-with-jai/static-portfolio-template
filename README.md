# OualiCode - Professional Portfolio Website

A fully responsive, modern portfolio website built with HTML, CSS, and JavaScript. Perfect for showcasing your work and services.

## Features

✨ **Fully Responsive Design**
- Mobile-first approach
- Works perfectly on all devices (mobile, tablet, desktop)
- Smooth animations and transitions

🎨 **Modern UI/UX**
- White and green color scheme
- Clean, professional design
- Glassmorphism effects
- Beautiful gradients

📱 **Multiple Pages**
- **Home** - Hero section with highlights and services
- **About** - Story, mission, vision, team, timeline
- **Services** - Detailed service descriptions, pricing, and process
- **Portfolio** - Filterable project gallery with case studies
- **Blog** - Searchable blog with categories
- **Contact** - Contact form, FAQ, location map

🚀 **High Performance**
- Fast loading times
- Optimized images
- Smooth scroll animations
- Efficient code structure

🌙 **Dark Mode**
- Toggle between light and dark themes
- Theme preference saved in localStorage
- Smooth transitions

♿ **Accessibility**
- Semantic HTML
- WCAG compliant
- Keyboard navigation support
- Screen reader friendly

## File Structure

```
portfolio-website/
├── index.html
├── about.html
├── services.html
├── portfolio.html
├── blog.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    └── images/
```

## Getting Started

### Installation

1. **Extract the ZIP file** to your desired location

2. **Open the project** in your code editor

3. **Open in browser** - Simply open `index.html` in your web browser

### No Installation Required!
This is a static website with no dependencies. Just open the HTML files in a browser and everything works out of the box.

## Customization

### Adding Your Own Images

1. **Replace Placeholder Images:**
   - Right-click on any image and select "Inspect"
   - Find the image URL
   - Replace with your own image URL

2. **Local Images:**
   - Create an `assets/images/` folder
   - Add your images there
   - Update image paths in HTML files
   - Images automatically scale to fit containers

### Editing Content

1. **Home Page** (`index.html`)
   - Update hero title and description
   - Modify social links
   - Edit featured services

2. **About Page** (`about.html`)
   - Change your story
   - Update mission and vision
   - Modify team information

3. **Services Page** (`services.html`)
   - Customize service descriptions
   - Update pricing
   - Modify process steps

4. **Portfolio Page** (`portfolio.html`)
   - Add/remove portfolio items
   - Update categories
   - Add case studies

5. **Blog Page** (`blog.html`)
   - Add new blog posts
   - Update categories
   - Modify published dates

6. **Contact Page** (`contact.html`)
   - Update contact information
   - Add/modify FAQ items
   - Update map embed

### Customizing Colors

Edit the CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #27ae60;      /* Main green color */
    --primary-dark: #1e8449;       /* Dark green */
    --primary-light: #d5f4e6;      /* Light green */
    --accent-color: #ff9800;       /* Orange accent */
    --text-dark: #2c3e50;          /* Dark text */
    --text-light: #7f8c8d;         /* Light text */
    --bg-white: #ffffff;           /* Background */
}
```

### Customizing Fonts

The website uses Google Fonts. To change fonts, update the font import in HTML files:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;600;700&display=swap" rel="stylesheet">
```

## Features Guide

### Navigation
- Sticky navbar with smooth scrolling
- Mobile hamburger menu
- Active link highlighting
- Theme toggle button

### Animations
- Fade-in animations on scroll
- Smooth hover effects
- Scroll-to-top button
- Ripple effect on buttons

### Interactive Elements
- Working contact form (front-end validation)
- Portfolio filter by category
- Blog search and filter
- FAQ accordion
- Newsletter signup

### Form Handling
The contact form includes:
- Client-side validation
- Email format checking
- Required field validation
- Success/error messages
- Smooth animations

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment

### Deploy to Netlify (Recommended)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your portfolio folder
3. Your site goes live instantly!

### Deploy to GitHub Pages
1. Create a repository on GitHub
2. Push your files to the `main` branch
3. Go to Settings > Pages > Select `main` branch
4. Your site is live at `username.github.io/repo-name`

### Deploy to Any Web Host
1. Upload all files to your hosting server
2. Make sure all file paths are correct
3. Your site is ready to go!

## Image Replacement Guide

### For External Images (Google Images, Unsplash, etc.)
```html
<!-- Original -->
<img src="https://via.placeholder.com/500x300/e8f5e9/27ae60?text=Your+Text" alt="Description">

<!-- Replace with your URL -->
<img src="https://your-image-url.com/image.jpg" alt="Description">
```

### For Local Images
```html
<!-- Create assets/images folder first -->
<img src="assets/images/your-image.jpg" alt="Description">
```

## JavaScript Features

- **Dark Mode Toggle** - Persistent theme saving
- **Mobile Menu** - Responsive hamburger menu
- **Form Validation** - Real-time form checking
- **Smooth Scrolling** - Animated page navigation
- **Lazy Loading** - Image optimization
- **Portfolio Filter** - Category-based filtering
- **Blog Search** - Real-time post search
- **FAQ Accordion** - Expandable Q&A sections

## Performance Tips

1. **Optimize Images**
   - Use compressed images
   - Use WebP format for better compression
   - Set proper image dimensions

2. **Minify Code**
   - Use online minifiers for CSS and JS
   - Remove unused code

3. **Enable Caching**
   - Configure server-side caching
   - Use a CDN for faster delivery

4. **Lazy Load Images**
   - Images load only when visible
   - Improves initial page load

## Troubleshooting

**Images not showing?**
- Check image file paths
- Ensure images are in correct folder
- Verify image URLs are accessible

**Form not working?**
- Check browser console for errors
- Ensure form has correct field names
- Verify form validation logic

**Styling issues?**
- Clear browser cache (Ctrl+Shift+Del)
- Hard refresh (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
- Check CSS file is linked correctly

**Mobile menu not working?**
- Check hamburger button visibility
- Verify JavaScript is loading
- Test in different browsers

## Credits

- **Icons** - Font Awesome (https://fontawesome.com)
- **Fonts** - Google Fonts (https://fonts.google.com)
- **Placeholder Images** - Placeholder.com, Google Images

## License

This template is free to use for personal and commercial projects.

## Support & Updates

For updates, improvements, or support:
- Check the original source for newer versions
- Customize as needed for your use case
- Keep a backup of original files

## Tips for Success

1. **Personalize Everything**
   - Replace placeholder text
   - Add your own images
   - Update all contact information

2. **Keep It Updated**
   - Add new portfolio items regularly
   - Write blog posts
   - Update your achievements

3. **Optimize for SEO**
   - Use descriptive alt text for images
   - Include relevant keywords
   - Create quality content

4. **Engage Your Audience**
   - Include clear CTAs
   - Make contact easy
   - Showcase your best work

---

**Happy building! 🚀**

For more information and support, visit the documentation or reach out to support.

Made with ❤️ by OualiCode
