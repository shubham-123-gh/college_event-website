# 🎯 TechnoCon - Lakshya 2019: College Event Website

![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Design-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A professional, responsive event management website for TechnoCon - Lakshya 2019, a national-level technical mega-event hosted by MIT World Peace University, Pune. The website showcases 17+ technical and managerial competitions with comprehensive event information, registration portal, and sponsor details.

**🌐 Live Demo:** [https://college-event-website-sigma.vercel.app](https://college-event-website-sigma.vercel.app)

---

## 📋 Table of Contents

- [Problem Statement](#problem-statement)
- [Solution Provided](#solution-provided)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Architecture](#project-architecture)
- [Folder Structure](#folder-structure)
- [Installation Guide](#installation-guide)
- [How to Run](#how-to-run)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [Learning Outcomes](#learning-outcomes)
- [Author Information](#author-information)
- [License](#license)

---

## 🔴 Problem Statement

Traditional event management approaches often rely on email, social media posts, or physical brochures to communicate event details to potential participants. This creates several challenges:

- **Limited Accessibility:** Information is scattered across multiple platforms
- **Poor User Experience:** Participants struggle to find comprehensive event details
- **Difficult Registration:** No centralized registration system
- **Lack of Engagement:** Inability to showcase event structure and schedule effectively
- **Mobile Unfriendliness:** Most solutions aren't optimized for mobile devices

There was a need for a modern, unified platform that could:
- Provide comprehensive event information
- Enable easy online registration
- Display event schedule and pricing transparently
- Showcase sponsors and partnerships
- Offer seamless experience across all devices

---

## ✅ Solution Provided

This project delivers a comprehensive, fully responsive event website that serves as a one-stop destination for all TechnoCon - Lakshya 2019 information:

### Core Features Implemented:

1. **Responsive Web Design** - Mobile-first approach ensuring perfect rendering on all device sizes
2. **Event Showcase** - Detailed display of 17+ technical, managerial, gaming, and workshop events
3. **Pricing Tiers** - Clear pricing structure for each event category
4. **Event Schedule** - Day-by-day event timeline with specific times
5. **Sponsor Portal** - Dedicated section for event sponsors and partners
6. **Contact Integration** - Embedded Google Maps and contact information
7. **Registration Gateway** - Accessible registration interface
8. **Performance Optimized** - Smooth animations and optimized loading

---

## ⭐ Key Features

### 1. **🎨 Modern Responsive Design**
   - Mobile-first approach with Bootstrap 4 framework
   - Fluid layouts that adapt to screens from 320px to 4K resolution
   - Touch-friendly UI elements optimized for mobile devices
   - Cross-browser compatibility (Chrome, Firefox, Safari, Edge)

### 2. **📅 Comprehensive Event Management**
   - 6 event wings: Hackathon, IT Events, Gaming, Workshops, Talks, and Management Competitions
   - 17+ individual competitions with detailed descriptions
   - Real-time countdown timer for event start
   - Event schedule with time slots and logistics

### 3. **💰 Transparent Pricing System**
   - Individual pricing for each event category (₹50 to ₹500 per participant/team)
   - Clear team size specifications
   - Prize pool display (₹2,00,000+ total prizes)
   - Easy-to-understand pricing cards

### 4. **🗺️ Interactive Location Features**
   - Embedded Google Maps showing venue location
   - Complete venue information (MIT World Peace University, Pune)
   - Contact details with direct call/email links
   - Location-based services integration

### 5. **🎯 Smooth User Interactions**
   - CSS animations and transitions for visual feedback
   - AOS (Animate On Scroll) library for scroll-triggered animations
   - Counter animations for statistics display
   - Smooth navigation and menu interactions

### 6. **📱 Multi-Page Information Architecture**
   - **Home (index.html):** Hero section, event showcase, about section, counters
   - **Events (events.html):** Detailed event schedule and pricing tables
   - **About (about.html):** Event overview and statistics
   - **Contact (contact.html):** Contact form and location map
   - **Sponsors (sponsors.html):** Sponsor information and statistics

### 7. **⚡ Performance Optimizations**
   - Lazy loading of images
   - Minified CSS and JavaScript files
   - Optimized font loading from Google Fonts
   - Efficient caching strategies

### 8. **🔗 Social Media Integration**
   - Direct links to Facebook and Instagram
   - Social sharing capabilities
   - Social media icons in footer

---

## 🛠️ Technologies Used

### **Frontend Stack**

| Component | Technology | Version/Details |
|-----------|-----------|-----------------|
| **Markup** | HTML5 | Semantic HTML, Meta tags for SEO |
| **Styling** | CSS3 | Custom styles + Bootstrap framework |
| **Framework** | Bootstrap | v4.1.0 - Grid system & components |
| **JavaScript** | Vanilla JS | jQuery for DOM manipulation |
| **Animations** | Animate.css | CSS animation library |
| **Scroll Effects** | AOS.js | Animate On Scroll library |
| **Carousel** | Owl Carousel | Image/content carousel plugin |
| **Popup** | Magnific Popup | Lightbox popup functionality |
| **Icons** | Icon Libraries | Ionicons, Flaticon, Icomoon |
| **Date/Time** | Bootstrap Datepicker | Date selection widget |
| **Maps** | Google Maps API | Interactive location mapping |
| **Fonts** | Google Fonts | Work Sans font family |

### **Key Libraries & Dependencies**

```json
{
  "CSS Libraries": [
    "animate.css - CSS animations",
    "aos.css - Scroll animations",
    "bootstrap.min.css - Framework styles",
    "ionicons.min.css - Icon sets",
    "icomoon.css - Icon fonts",
    "magnific-popup.css - Lightbox styles"
  ],
  "JavaScript Libraries": [
    "jQuery 3.x - DOM manipulation",
    "Popper.js - Positioning engine",
    "Bootstrap.js - Framework functionality",
    "Owl Carousel - Carousel plugin",
    "AOS.js - Scroll animations",
    "Scrollax.js - Parallax scrolling"
  ]
}
```

### **Build & Deployment**

| Tool | Purpose |
|------|---------|
| **Prepros** | CSS/SCSS preprocessing and file watching |
| **Vercel** | Hosting and deployment platform |
| **Git** | Version control |

---

## 📐 Project Architecture

### **Architecture Overview**

```
Client Browser
     ↓
┌─────────────────────────────────────┐
│   Static HTML Pages (5 pages)       │
│  - index.html (Home)                │
│  - events.html (Event Details)      │
│  - about.html (Event Info)          │
│  - contact.html (Contact/Location)  │
│  - sponsors.html (Partners)         │
└──────────┬──────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│   CSS & JavaScript Layer            │
│  - Bootstrap Framework              │
│  - Custom Styles (CSS3)             │
│  - jQuery & Vanilla JS              │
│  - Animation Libraries              │
└──────────┬──────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│   External Services                 │
│  - Google Fonts API                 │
│  - Google Maps API                  │
│  - CDN Resources                    │
└─────────────────────────────────────┘
```

### **Request Flow**

1. User opens website URL
2. Browser loads index.html (entry point)
3. CSS stylesheets parse and render layout
4. JavaScript executes DOM manipulation
5. External APIs (Google Maps/Fonts) load asynchronously
6. User interactions trigger event handlers
7. Smooth animations and transitions execute

### **Component Interaction**

```
Navigation Bar
     ↓
├─ Home Page
│   ├─ Hero Section with Countdown Timer
│   ├─ Event Showcase (Pricing Cards)
│   ├─ About Section
│   └─ Statistics Counter
│
├─ Events Page
│   ├─ Event Schedule (Tabbed Interface)
│   └─ Detailed Pricing Tables
│
├─ About Page
│   ├─ Event Overview
│   └─ Statistics Display
│
├─ Contact Page
│   ├─ Contact Form
│   ├─ Location Information
│   └─ Google Maps Integration
│
└─ Sponsors Page
    ├─ Sponsor Information
    └─ Event Statistics
```

---

## 📁 Folder Structure

```
college_event-website/
│
├── 📄 index.html                 # Home page - main entry point
├── 📄 events.html                # Event schedule and details
├── 📄 about.html                 # Event information page
├── 📄 contact.html               # Contact form and maps
├── 📄 sponsors.html              # Sponsors information
│
├── 📁 css/                       # Stylesheets directory
│   ├── style.css                 # Main Bootstrap & custom styles (240KB)
│   ├── custom-style.css          # Additional custom styles
│   ├── bootstrap.min.css         # Bootstrap framework (140KB)
│   ├── animate.css               # Animation library (73KB)
│   ├── aos.css                   # Scroll animations (25KB)
│   ├── ionicons.min.css          # Icon fonts (46KB)
│   ├── icomoon.css               # Icon fonts (79KB)
│   ├── magnific-popup.css        # Lightbox styles
│   ├── owl.carousel.min.css      # Carousel styles
│   ├── flaticon.css              # Flaticon library
│   └── bootstrap-datepicker.css  # Date picker styles
│
├── 📁 js/                        # JavaScript files directory
│   ├── jquery.min.js             # jQuery library
│   ├── bootstrap.min.js          # Bootstrap functionality
│   ├── popper.min.js             # Popper for dropdowns
│   ├── main.js                   # Main application logic
│   ├── aos.js                    # Scroll animation script
│   ├── owl.carousel.min.js       # Carousel functionality
│   ├── scrollax.min.js           # Parallax scrolling
│   ├── jquery.magnific-popup.min.js # Lightbox functionality
│   └── scrolling-nav.js          # Navigation scrolling
│
├── 📁 images/                    # Image assets
│   ├── bg*.png                   # Background images
│   ├── MIT-WPU-logo.png         # University logo
│   ├── tctext.png               # Event logo
│   ├── sidelogo.png             # Side branding
│   ├── person_*.jpg             # Profile images
│   ├── tlsl.png                 # Navigation logo
│   └── [event-related images]   # Event promotional images
│
├── 📁 fonts/                     # Custom fonts directory
│   └── [font files]             # Font family files
│
├── 📁 attachments/              # PDF documents
│   ├── Lakshya - 2 Day Mega Event Schedule.pdf
│   └── Lakshya - Event Rules.pdf
│
├── 📁 scss/                     # SCSS source files (optional)
│   └── [SCSS source files]
│
└── prepros-6.config             # Prepros build configuration

Key File Sizes:
- style.css: 240 KB (main stylesheet)
- bootstrap.min.css: 140 KB
- html files: 9-29 KB each
- Total Size: ~5.9 MB (repository)
```

### **Static File Types**

- **HTML Files:** 5 pages providing content structure
- **CSS Files:** 12+ stylesheets for layout and design
- **JavaScript Files:** 15+ scripts for interactivity
- **Images:** 20+ image assets for visual content
- **Fonts:** Google Fonts + custom icon fonts
- **Documents:** Event schedule and rules PDFs

---

## 🚀 Installation Guide

### **Prerequisites**

- Web browser (Chrome, Firefox, Safari, or Edge)
- Code editor (VS Code, Sublime Text, or similar)
- Git installed on your system
- Node.js (optional, for local server)
- Prepros (for SCSS compilation - optional)

### **Step 1: Clone the Repository**

```bash
# Clone from GitHub
git clone https://github.com/shubham-123-gh/college_event-website.git

# Navigate to project directory
cd college_event-website
```

### **Step 2: Install Dependencies (Optional)**

If you want to set up a local development environment:

```bash
# Install Live Server extension in VS Code, or use Python's built-in server:

# Python 3.x
python -m http.server 8000

# Python 2.x
python -m SimpleHTTPServer 8000

# Node.js http-server
npm install -g http-server
http-server
```

### **Step 3: Configuration (Optional)**

To customize the website:

```bash
# For SCSS compilation (if using Prepros)
1. Open prepros-6.config in Prepros
2. Configure output directories for CSS
3. Enable auto-compilation

# For Google Maps API
1. Get API key from Google Cloud Console
2. Replace API key in contact.html line ~189
3. Update map configuration as needed
```

### **Step 4: Environment Setup**

```bash
# No additional environment variables needed for basic setup
# All resources are served statically or via CDN

# Optional: Create .env file for API keys (if needed in future)
GOOGLE_MAPS_API_KEY=your_key_here
CONTACT_FORM_EMAIL=your_email@example.com
```

---

## ▶️ How to Run the Project

### **Method 1: Direct File Opening (Simplest)**

```bash
# Open index.html directly in your browser
# File -> Open File (in browser)
# Or double-click index.html
```

### **Method 2: Local Server with Python**

```bash
# Navigate to project directory
cd college_event-website

# Python 3.x (recommended)
python -m http.server 8000

# Then open browser and go to:
# http://localhost:8000
```

### **Method 3: Live Server (VS Code)**

```bash
# Install Live Server extension in VS Code
# Right-click on index.html
# Select "Open with Live Server"
# Browser automatically opens at http://127.0.0.1:5500
```

### **Method 4: Using Node.js http-server**

```bash
# Install globally (if not already installed)
npm install -g http-server

# Start server in project directory
http-server

# Open browser to:
# http://localhost:8080
```

### **Method 5: Using Vercel (Production)**

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy from project directory
vercel

# Follow prompts to connect GitHub repository
# Website will be live at: https://college-event-website-sigma.vercel.app
```

### **Access Different Pages**

Once running, access these URLs:

```
Home Page:       http://localhost:8000/index.html
Events Page:     http://localhost:8000/events.html
About Page:      http://localhost:8000/about.html
Contact Page:    http://localhost:8000/contact.html
Sponsors Page:   http://localhost:8000/sponsors.html
```

### **Browser DevTools Testing**

```bash
# F12 or Right-click → Inspect to:
- Test responsive design (Toggle device toolbar)
- Debug JavaScript console
- Check network requests
- Inspect CSS styles
- Monitor performance
```

---

## 📸 Screenshots

### **Homepage Hero Section**
```
[Screenshot Placeholder]
Desktop view showing:
- MIT WPU logo and TechnoCon branding
- "Lakshya 2019" mega-event title
- Event dates: 8th and 9th March, 2019
- Countdown timer (Days, Hours, Minutes, Seconds)
```

### **Event Showcase Section**
```
[Screenshot Placeholder]
Shows event cards in grid layout:
- MIT Hackathon (₹300/team) - MEGA EVENT
- IT Competitions (₹100/participant) - COMPETITIONS
- Managerial Competitions (₹100/participant)
- Workshop (₹200/participant)
- Talks (₹50/participant)
- All Day Events (₹200-300/participant)
```

### **Event Schedule Page**
```
[Screenshot Placeholder]
Tabbed interface showing:
- Day 01: 08 March 2019 (11 AM - 5 PM)
  * MIT Hackathon
  * Machine Learning Workshop
- Day 02: 09 March 2019
  * Various competitions and talks
```

### **Contact & Location**
```
[Screenshot Placeholder]
Shows:
- Contact form with Name, Email, Subject, Message fields
- Embedded Google Maps showing MIT WPU, Kothrud, Pune
- Contact information (phone, email, address)
```

### **Sponsors Page**
```
[Screenshot Placeholder]
Displays:
- Event statistics (30 Speakers, 50,000+ Students, 17 Events, ₹2,00,000+ Prizes)
- Sponsor logos and information
- Partner organizations
```

### **Mobile Responsive View**
```
[Screenshot Placeholder]
Shows:
- Hamburger navigation menu on mobile
- Single-column layout on small screens
- Touch-friendly buttons and links
- Optimized font sizes for readability
```

### **Navigation & Footer**
```
[Screenshot Placeholder]
Desktop navigation showing:
- Home | Events | Sponsors | Contact | About | Register
- Dark professional design
- Footer with social media links and quick links
```

---

## 🔮 Future Enhancements

### **Phase 2 Improvements**

1. **Backend Integration**
   - Node.js/Express server for form handling
   - Database (MongoDB/PostgreSQL) for registrations
   - Email notification system
   - Admin dashboard for event management

2. **User Authentication**
   - User registration and login system
   - Profile management for participants
   - Password reset functionality
   - Social media login integration

3. **Enhanced Registration**
   - Online payment gateway integration (Razorpay/PayPal)
   - Real-time registration status
   - QR code generation for tickets
   - Email confirmation and reminders

4. **Interactive Features**
   - Live event updates and announcements
   - Real-time participant leaderboard
   - Event feedback/rating system
   - Chat/messaging for participants

5. **Analytics & Reporting**
   - Google Analytics integration
   - Event attendance tracking
   - Participation statistics dashboard
   - Export reports (CSV/PDF)

6. **Content Management**
   - CMS integration for dynamic content
   - Multi-language support
   - Blog section for event updates
   - News/announcements feed

7. **Advanced Design**
   - Progressive Web App (PWA) capabilities
   - Dark mode toggle
   - Advanced form validation
   - Accessibility improvements (WCAG 2.1 AA)

8. **Performance**
   - Service workers for offline functionality
   - Image optimization and WebP format
   - Code splitting and lazy loading
   - CDN implementation for static assets

---

## 📚 Learning Outcomes

### **Frontend Development Skills Acquired**

#### **HTML5 & Semantic Markup**
- ✅ Semantic HTML structure best practices
- ✅ Meta tags for SEO optimization
- ✅ Form creation and validation
- ✅ Accessibility considerations (alt text, ARIA labels)

#### **CSS3 & Responsive Design**
- ✅ Flexbox and CSS Grid layouts
- ✅ Media queries for responsive design
- ✅ CSS animations and transitions
- ✅ CSS variables and custom properties
- ✅ Pseudo-elements and pseudo-classes

#### **Bootstrap Framework**
- ✅ Bootstrap grid system (12-column layout)
- ✅ Responsive components (navbar, buttons, cards)
- ✅ Bootstrap utilities and helper classes
- ✅ Component customization and theming

#### **JavaScript Fundamentals**
- ✅ DOM manipulation with jQuery
- ✅ Event handling (click, scroll, load)
- ✅ Asynchronous operations
- ✅ JavaScript plugins and libraries integration

#### **Design & UX Principles**
- ✅ Mobile-first design approach
- ✅ User interface design best practices
- ✅ Color theory and typography
- ✅ Visual hierarchy and spacing
- ✅ Accessibility and inclusive design

#### **Performance Optimization**
- ✅ Page load speed optimization
- ✅ Image optimization techniques
- ✅ Caching strategies
- ✅ CSS/JS minification

#### **Third-Party Integration**
- ✅ Google Fonts API integration
- ✅ Google Maps API implementation
- ✅ External library integration (Owl Carousel, AOS, etc.)
- ✅ CDN resource linking

#### **Version Control & Collaboration**
- ✅ Git and GitHub workflow
- ✅ Commit message best practices
- ✅ Repository management
- ✅ Collaboration practices

#### **Web Deployment**
- ✅ Static site hosting (Vercel)
- ✅ Domain configuration
- ✅ CI/CD pipeline basics
- ✅ Production deployment practices

---

## 👨‍💻 Author Information

**Project Developer:** Shubham  
**GitHub Profile:** [@shubham-123-gh](https://github.com/shubham-123-gh)  
**Email:** [Contact via GitHub]  

### **Designer & Contributors**
- **Design:** [Contributors' names and roles]
- **Content:** Event organizers from MIT World Peace University
- **Coordination:** TechnoCon Event Team

### **Special Credits**
- Hosted at: MIT World Peace University, Pune
- Event Organizers: TechnoCon Committee
- Contact Leads: Sanjay Chandrakant Khubchandani, Ankit Mahesh Gupta

---

## 📄 License

This project is licensed under the **MIT License** - see below for details.

### **MIT License Summary**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software to use, modify, distribute, and sublicense the code, subject to the conditions below:

**Terms:**
- ✅ **Use:** Freely use this software for any purpose
- ✅ **Modify:** Change and adapt the code for your needs
- ✅ **Distribute:** Share copies with others
- ✅ **Sublicense:** Grant others rights to use your modified version

**Conditions:**
- ⚠️ Include a copy of the license in any distribution
- ⚠️ Retain all copyright and license notices
- ⚠️ Provide clear disclosure of changes made

**Disclaimer:**
- ⚠️ Software provided "as-is" without warranty
- ⚠️ Authors not liable for any damages or issues

For full license text, see: [MIT License](https://opensource.org/licenses/MIT)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📞 Support & Contact

For questions, suggestions, or issues:

- **Email:** technocon.mitwpu@gmail.com
- **Phone:** 
  - Sanjay: +91-96014-20100
  - Ankit: +91-70200-44216
- **Website:** [MIT World Peace University](https://mitwpu.edu.in)
- **Location:** MIT School of Management, Kothrud, Pune, Maharashtra 411038

---

## 🔗 Quick Links

- 🌐 [Live Website](https://college-event-website-sigma.vercel.app)
- 📧 [Email Event Organizers](mailto:technocon.mitwpu@gmail.com)
- 🏫 [MIT World Peace University](https://mitwpu.edu.in)
- 📱 [Facebook](https://facebook.com/mitwpu.technocon)
- 📸 [Instagram](https://instagram.com/technocon.mitwpu)

---

## 📈 Project Statistics

| Metric | Value |
|--------|-------|
| **Repository Size** | 5.9 MB |
| **HTML Pages** | 5 |
| **CSS Files** | 12+ |
| **JavaScript Files** | 15+ |
| **Image Assets** | 20+ |
| **Total Events** | 17+ |
| **Lines of Code** | ~3000+ |
| **Load Time** | <2 seconds |

---

**Last Updated:** July 10, 2026  
**Project Status:** ✅ Completed & Live  
**Maintenance:** Active

---

<div align="center">

### ⭐ If you found this project helpful, please consider giving it a star! ⭐

Made with ❤️ by [Shubham](https://github.com/shubham-123-gh)

</div>
