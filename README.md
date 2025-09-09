# Ashwarya Kadam - Portfolio Website

A modern, responsive, and interactive portfolio website built with HTML, CSS, and JavaScript. Features a beautiful design with smooth animations, dark/light theme toggle, and mobile-first responsive layout.

## 🚀 Features

### Design & UI
- **Modern Design**: Clean, professional layout with gradient backgrounds and smooth animations
- **Dark/Light Theme**: Toggle between light and dark themes with persistent storage
- **Responsive Layout**: Mobile-first design that works perfectly on all devices
- **Smooth Animations**: CSS animations and JavaScript-powered interactions
- **Particle Background**: Animated particle system in the hero section

### Interactive Elements
- **Smooth Scrolling**: Navigation with smooth scroll behavior
- **Animated Skill Bars**: Progress bars that animate when scrolled into view
- **Hover Effects**: Interactive hover effects on cards, buttons, and icons
- **Typing Animation**: Hero title with typewriter effect
- **Parallax Effects**: Subtle parallax scrolling for floating elements
- **3D Tilt Effects**: Project cards with 3D tilt on mouse movement

### Sections
1. **Hero Section**: Eye-catching introduction with animated elements
2. **About**: Personal information with animated statistics
3. **Skills**: Technology skills with animated progress bars and icons
4. **Projects**: Portfolio showcase with hover effects and links
5. **Experience**: Timeline of internships and work experience
6. **Contact**: Contact form with validation and social media links

### Technical Features
- **Form Validation**: Real-time form validation with visual feedback
- **Notification System**: Toast notifications for user feedback
- **Keyboard Navigation**: Keyboard shortcuts for theme toggle and menu
- **Performance Optimized**: Debounced scroll events and efficient animations
- **PWA Ready**: Service worker registration for offline capabilities

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and accessibility
- **CSS3**: Modern CSS with custom properties, flexbox, and grid
- **JavaScript (ES6+)**: Interactive functionality and animations
- **Font Awesome**: Icons for UI elements
- **Google Fonts**: Poppins font family

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: 480px to 767px
- **Small Mobile**: Below 480px

## 🎨 Customization Guide

### Colors and Themes
The website uses CSS custom properties for easy theming. Edit the `:root` variables in `styles.css`:

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f093fb;
    /* ... other variables */
}
```

### Content Updates

#### Personal Information
1. **Name**: Update in the hero section and page title
2. **Contact Info**: Update email, phone, and location in the contact section
3. **Social Links**: Update social media links in the contact section

#### Skills Section
1. **Add/Remove Skills**: Modify the `.skill-items` in the HTML
2. **Update Percentages**: Change the `data-width` attributes
3. **Add Technology Icons**: Add new `.tech-icon` elements

#### Projects Section
1. **Add Projects**: Duplicate `.project-card` elements
2. **Update Content**: Modify project titles, descriptions, and tech tags
3. **Add Links**: Update project and GitHub links

#### Experience Section
1. **Add Timeline Items**: Duplicate `.timeline-item` elements
2. **Update Content**: Modify job titles, companies, dates, and descriptions
3. **Add Achievements**: Update the achievement lists

### Images
Replace placeholder elements with actual images:
1. **Profile Image**: Update `.image-placeholder` with your photo
2. **Project Images**: Replace `.project-placeholder` with project screenshots
3. **About Image**: Update `.image-placeholder-large` with a relevant image

## 🚀 Getting Started

1. **Clone or Download**: Get the files to your local machine
2. **Open**: Open `index.html` in your web browser
3. **Customize**: Edit the content according to your information
4. **Deploy**: Upload to your web hosting service

### Local Development
For local development with live reload, you can use:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🎯 Performance Tips

1. **Optimize Images**: Compress images before adding them
2. **Minify Files**: Minify CSS and JavaScript for production
3. **CDN**: Use CDN for external libraries
4. **Lazy Loading**: Implement lazy loading for images if needed

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you make improvements, consider sharing them back with the community!

## 📞 Support

If you have any questions or need help customizing your portfolio, feel free to reach out!

---

**Happy Coding! 🚀**



