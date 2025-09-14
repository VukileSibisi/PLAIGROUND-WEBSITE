# PLAIGROUND - Web Design Agency Website

A modern, responsive multi-page website for a web design agency featuring a dark theme, glass-morphism effects, and interactive elements.

## 🚀 Features

### Design & UI
- **Dark Mode Aesthetic** with vibrant accent colors (#00ff88, #6093ff)
- **Glass-morphism Effects** with backdrop blur and transparency
- **Modern Typography** using Poppins font family
- **Tech-inspired Elements** including grid patterns and binary code accents
- **Smooth Animations** and hover effects throughout

### Responsive Design
- **Mobile-first Approach** with hamburger menu for mobile devices
- **Tablet & Desktop Optimized** layouts
- **Flexible Grid Systems** that adapt to all screen sizes
- **Touch-friendly Interface** elements

### Pages & Functionality
- **Home Page**: Hero section with animated elements and featured work preview
- **About Page**: Company information, animated counters, and team member profiles
- **Services Page**: Interactive service cards with Font Awesome icons
- **Contact Page**: Functional contact form with localStorage integration

### Interactive Elements
- **Smooth Page Transitions** between sections
- **Animated Counters** on the About page
- **Hover Effects** on cards and buttons
- **Ripple Effects** on button clicks
- **Scroll-triggered Animations** using Intersection Observer
- **Form Validation** with real-time feedback

## 📁 Project Structure

```
plaiground-website/
├── index.html          # Main HTML file
├── style.css           # All CSS styles and animations
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── images/             # Image assets (if added)
    └── stars.svg       # Hero section image
```

## 🛠️ Technologies Used

- **HTML5** - Semantic markup and structure
- **CSS3** - Modern styling with CSS Grid, Flexbox, and animations
- **JavaScript (ES6+)** - Interactive functionality and DOM manipulation
- **Font Awesome** - Professional icons for services and contact info
- **Google Fonts** - Poppins font family for typography

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation
1. Clone or download the project files
2. Ensure all files are in the same directory:
   - `index.html`
   - `style.css`
   - `script.js`
3. Open `index.html` in your web browser

### Local Development
For local development, you can use any static file server:

```bash
# Using Python (if installed)
python -m http.server 8000

# Using Node.js (if installed)
npx serve .

# Using PHP (if installed)
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 📱 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🎨 Customization

### Colors
Modify the CSS variables in `style.css` to change the color scheme:

```css
:root {
    --primary-color: #00ff88;    /* Main accent color */
    --secondary-color: #6093ff;  /* Secondary accent color */
    --bg-primary: #0a0a0a;       /* Main background */
    --text-primary: #ffffff;     /* Main text color */
}
```

### Content
- **Company Information**: Update contact details in the Contact page
- **Team Members**: Modify team information in the About page
- **Services**: Add or modify services in the Services page
- **Logo**: Replace the text logo with an actual image

### Images
- Add your logo to replace the text-based logo
- Replace the hero section image (`images/stars.svg`) with your own
- Add project images to the Featured Work section

## 📋 Contact Form

The contact form includes:
- **Form Fields**: Name, Email, Company, Project Details, Budget Range
- **Validation**: Real-time form validation with error messages
- **Storage**: Submissions are stored in browser localStorage
- **Success Message**: Confirmation message after submission

### Accessing Form Submissions
Form submissions are stored in browser localStorage. To view them:

1. Open browser Developer Tools (F12)
2. Go to Application/Storage tab
3. Find "Local Storage" and click on your domain
4. Look for "contactSubmissions" key

Or use the JavaScript console:
```javascript
// View all submissions
console.log(JSON.parse(localStorage.getItem('contactSubmissions')));

// Clear all submissions
localStorage.removeItem('contactSubmissions');
```

## 🔧 Development

### Adding New Pages
1. Create a new page container in `index.html`:
```html
<div id="newpage" class="page-container hidden">
    <!-- Page content -->
</div>
```

2. Add navigation link:
```html
<li><a href="#" class="nav-link" onclick="showPage('newpage')">New Page</a></li>
```

3. The JavaScript will automatically handle page switching.

### Adding New Animations
1. Define CSS animation in `style.css`
2. Add JavaScript trigger in `script.js`
3. Use the `fade-in` class for scroll-triggered animations

### Modifying Styles
- All styles are organized in logical sections in `style.css`
- Use CSS variables for consistent theming
- Mobile-first responsive design with breakpoints at 768px and 480px

## 📊 Performance

- **Optimized Images**: Use WebP format when possible
- **Minified Assets**: Consider minifying CSS and JS for production
- **Caching**: External resources are cached by browsers
- **Lazy Loading**: Images can be lazy-loaded for better performance

## 🐛 Troubleshooting

### Common Issues

**Icons not displaying:**
- Ensure Font Awesome CDN is loaded
- Check internet connection for CDN access

**Animations not working:**
- Verify JavaScript is enabled in browser
- Check browser console for errors

**Form not submitting:**
- Check that all required fields are filled
- Verify JavaScript is enabled
- Check browser console for errors

**Mobile menu not working:**
- Ensure JavaScript is enabled
- Check for JavaScript errors in console

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support or questions:
- Email: hello@plaiground.com
- Phone: +27686457275

## 🎯 Future Enhancements

- [ ] Add a blog section
- [ ] Implement a portfolio gallery
- [ ] Add client testimonials carousel
- [ ] Integrate with a backend for form submissions
- [ ] Add dark/light mode toggle
- [ ] Implement search functionality
- [ ] Add multi-language support

---

**PLAIGROUND** - Creating exceptional digital experiences through innovative design and cutting-edge technology.
