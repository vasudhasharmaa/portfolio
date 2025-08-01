# Vasudha Sharma - Portfolio Website

A modern, responsive portfolio website showcasing Vasudha Sharma's skills, projects, experience, and achievements. Built with HTML, CSS, and JavaScript.

## 🌟 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, scroll animations, and smooth transitions
- **Contact Form**: Functional contact form with validation
- **Social Media Integration**: Links to LinkedIn, GitHub, and email
- **Professional Sections**: About, Experience, Projects, Education, Leadership, and Contact

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── README.md           # This file
└── vasudha_resume_final.pdf  # Resume (for reference)
```

## 🚀 Getting Started

1. **Open the website**: Simply open `index.html` in your web browser
2. **Local development**: Use a local server for best experience
3. **Deploy**: Upload all files to your web hosting service

## 🎨 Customization Guide

### Personal Information
Update the following in `index.html`:

- **Name**: Replace "Vasudha Sharma" with your name
- **Contact Details**: Update email, phone, and social media links
- **Location**: Change "New Delhi, India" to your location
- **Profile Image**: Replace the placeholder image URL with your actual photo

### Skills Section
Modify the skills in the About section:
```html
<div class="skill-category">
    <h4>Programming Languages</h4>
    <div class="skill-tags">
        <span class="skill-tag">Your Skill</span>
        <!-- Add more skills -->
    </div>
</div>
```

### Projects
Update the projects section with your own projects:
```html
<div class="project-card">
    <div class="project-image">
        <img src="your-project-image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span class="tech-tag">Technology Used</span>
        </div>
        <div class="project-links">
            <a href="live-demo-link" class="project-link" target="_blank">
                <i class="fas fa-external-link-alt"></i> Live Demo
            </a>
            <a href="github-link" class="project-link" target="_blank">
                <i class="fab fa-github"></i> Code
            </a>
        </div>
    </div>
</div>
```

### Experience
Update the experience timeline with your work history:
```html
<div class="timeline-item">
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <h4>Company Name</h4>
        <p class="timeline-date">Start Date - End Date</p>
        <p>Job description...</p>
        <ul class="experience-details">
            <li>Key achievement 1</li>
            <li>Key achievement 2</li>
        </ul>
    </div>
</div>
```

### Education & Certifications
Update your educational background and certifications:
```html
<div class="education-item">
    <h3>Your Degree</h3>
    <h4>University Name</h4>
    <p class="education-date">Year - Year</p>
    <p class="education-details">CGPA: X.XX / 10</p>
</div>
```

### Leadership & Involvement
Add your extracurricular activities and leadership roles:
```html
<div class="leadership-item">
    <div class="leadership-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <div class="leadership-content">
        <h3>Your Role, Organization</h3>
        <p class="leadership-date">Year - Year</p>
        <p>Description of your involvement...</p>
    </div>
</div>
```

## 🎯 Color Scheme

The current color scheme uses:
- **Primary**: `#667eea` (Blue)
- **Secondary**: `#764ba2` (Purple)
- **Accent**: `#ffd89b` to `#19547b` (Gradient)

To change colors, update the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-gradient: linear-gradient(45deg, #ffd89b, #19547b);
}
```

## 📱 Responsive Design

The website is fully responsive with breakpoints at:
- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🔧 JavaScript Features

- **Mobile Navigation**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Smooth navigation between sections
- **Scroll Animations**: Elements animate as they come into view
- **Form Validation**: Contact form with email validation
- **Typing Animation**: Hero title typing effect
- **Counter Animation**: Animated statistics
- **Parallax Effects**: Subtle parallax on hero section

## 📧 Contact Form

The contact form includes:
- Name, email, subject, and message fields
- Email validation
- Success/error notifications
- Form reset after submission

## 🌐 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 📝 License

This portfolio template is free to use and modify for personal and commercial projects.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you make improvements, consider sharing them!

## 📞 Support

If you need help customizing this portfolio, feel free to reach out!

---

**Built with ❤️ for showcasing professional achievements and skills** 