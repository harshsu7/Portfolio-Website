# Personal Portfolio Website - Business Analyst

A modern, responsive portfolio website designed specifically for Business Analysts, Data Analysts, and Finance Analysts. Built with pure HTML, CSS, and JavaScript - no frameworks required!

## ✨ Features

- **Modern Design**: Clean, professional layout optimized for recruiters
- **Fully Responsive**: Works flawlessly on desktop, tablet, and mobile
- **Dark/Light Mode**: Toggle between themes with smooth transitions
- **Smooth Animations**: Subtle fade-ins, slide-ins, and hover effects
- **Interactive Navigation**: Fixed header with smooth scroll navigation
- **Professional Sections**:
  - Hero with professional photo and tagline
  - About Me with key highlights
  - Work Experience timeline
  - Education with honors and coursework
  - Certifications showcase
  - Skills with visual progress indicators
  - Featured projects with metrics
  - Hobbies and interests
  - Contact form and information

## 🚀 Technologies Used

- **HTML5** for semantic structure
- **CSS3** with custom properties and modern features
- **Vanilla JavaScript** for interactivity
- **Lucide Icons** for beautiful icons
- **CSS Animations** and **Intersection Observer** for smooth effects
- **Responsive design** with mobile-first approach
- **No frameworks or dependencies** - just modern web standards!

## 📁 Project Structure

```
├── index.html              # Main HTML file
├── styles/
│   └── main.css           # All styles and themes
├── scripts/
│   └── main.js            # All JavaScript functionality
├── assets/                 # Images and documents
│   ├── favicon.ico        # Site icon
│   └── resume.pdf         # Resume file (add your own)
└── README.md              # This file
```

## 🎨 Customization Guide

### 1. Personal Information

**Update Hero Section** (`index.html` lines 140-145):
```html
<!-- Update name and title -->
<h1 class="hero-title">Your Name</h1>
<p class="hero-tagline">Your Professional Title | Your Expertise | Your Value Proposition</p>
```

**Update Contact Information** (`index.html` lines 1650-1700):
```html
<!-- Update email addresses throughout the file -->
<a href="mailto:your.email@example.com" class="contact-item">
    <!-- Update phone number -->
    <a href="tel:+1234567890" class="contact-item">
```

### 2. Professional Content

**Work Experience** (`index.html` lines 200-400):
- Update company names, positions, dates in the timeline section
- Modify achievements lists and skills tags
- Replace with your actual job history

**Education** (`index.html` lines 500-700):
- Replace degree information, schools, and GPAs
- Update coursework and honors
- Modify additional certifications

**Skills** (`index.html` lines 900-1200):
- Adjust skill levels by changing `data-level` attributes
- Add or remove skill categories
- Update skill descriptions

**Projects** (`index.html` lines 1300-1600):
- Replace project information and images
- Update project descriptions and metrics
- Modify GitHub and demo links

### 3. Images and Assets

**Profile Photo**:
- Replace the Unsplash image URL in `index.html` (line 135)
- Use a professional headshot, ideally 400x400px or larger

**Project Images**:
- Update image URLs in the project cards section
- Use high-quality screenshots or relevant project visuals

**Resume File**:
- Add your resume file to `/assets/resume.pdf`
- The download functionality is handled in `scripts/main.js`

### 4. Styling and Theme

**Colors and Theme**:
- All colors are defined as CSS custom properties in `styles/main.css`
- Light and dark mode variables are clearly separated
- Change the `:root` and `.dark` variables to customize colors

**Animations**:
- Scroll animations use Intersection Observer API in `scripts/main.js`
- Hover effects are defined in CSS with smooth transitions
- Modify animation durations and easing in the CSS file

### 5. Content Sections

**Adding New Sections**:
1. Add a new `<section>` element in `index.html`
2. Add corresponding styles in `styles/main.css` 
3. Update navigation links in the header
4. Add any JavaScript functionality to `scripts/main.js`

**Removing Sections**:
1. Remove the section from `index.html`
2. Remove related CSS styles
3. Remove navigation links from the header

## 🌐 Deployment Options

### GitHub Pages
1. Upload all files to your GitHub repository
2. Enable GitHub Pages in repository settings
3. Set source to "Deploy from a branch" and select main branch

### Netlify
1. Connect your GitHub repository to Netlify
2. No build command needed - deploy directly
3. Set publish directory to root `/`

### Vercel
1. Import your project to Vercel
2. Deploy as a static site (no build process needed)

### Traditional Web Hosting
1. Upload all files (`index.html`, `styles/`, `scripts/`, `assets/`) to your web server
2. Ensure `index.html` is the main file
3. No build process required!

## 📱 Responsive Design

The portfolio is fully responsive with breakpoints:
- **Mobile**: < 768px
- **Tablet**: 768px - 1024px  
- **Desktop**: > 1024px

All components adapt to different screen sizes with mobile-first design principles.

## ♿ Accessibility Features

- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Focus indicators
- Color contrast compliance
- Screen reader friendly

## 🎯 SEO Optimization

- Semantic HTML structure
- Meta tags for social sharing
- Proper heading hierarchy
- Alt text for images
- Fast loading performance

## 🚀 Performance Features

- Pure vanilla JavaScript - no framework overhead
- Optimized CSS with modern features
- Intersection Observer for efficient scroll animations
- Throttled scroll events for smooth performance
- Lazy loading capability built-in
- Minimal HTTP requests

## 📞 Support

If you need help customizing this portfolio:

1. **Documentation**: Review this README thoroughly
2. **Code Comments**: Most components have inline comments
3. **Component Structure**: Each section is self-contained
4. **Styling Guide**: Tailwind classes are documented

## 📝 License

This portfolio template is open source and available under the MIT License.

## 🎯 Getting Started

1. **Download the files**: Save `index.html`, `styles/main.css`, and `scripts/main.js`
2. **Customize content**: Update personal information, work experience, and projects
3. **Add your assets**: Replace images and add your resume file to `/assets/`
4. **Test locally**: Open `index.html` in your browser
5. **Deploy**: Upload to your preferred hosting service

## 🔧 Browser Support

- **Modern browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Mobile browsers**: iOS Safari, Chrome Mobile, Samsung Internet
- **Features**: CSS Grid, Flexbox, Intersection Observer, CSS Custom Properties
- **Fallbacks**: Graceful degradation for older browsers

## ⌨️ Keyboard Shortcuts

- **H**: Go to Home section
- **A**: Go to About section  
- **E**: Go to Experience section
- **S**: Go to Skills section
- **P**: Go to Projects section
- **C**: Go to Contact section
- **Escape**: Close mobile menu

---

**Created for Business Analysts, Data Analysts, and Finance Professionals**

Transform your career with a portfolio that showcases your analytical skills and business impact. This template is specifically designed to highlight the expertise that recruiters look for in analyst roles - and it's built with simple HTML, CSS, and JavaScript that anyone can customize!

Good luck with your job search! 🎯