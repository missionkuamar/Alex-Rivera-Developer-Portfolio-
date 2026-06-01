# 🚀 NexusDev Portfolio - Developer Portfolio Website

![Portfolio Preview](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?w=1200&h=400&fit=crop)

A modern, fully responsive developer portfolio website built with **React.js**, **Vite**, and **Tailwind CSS**. Features stunning animations, a projects grid, skills showcase with animated progress bars, and a contact form with local storage persistence.

## ✨ Features

- **🎯 Hero Section** - Eye-catching gradient text, CTA buttons, and floating animated icons
- **💪 Skills Animation** - Interactive skill cards with animated progress bars and pulse effects
- **📁 Projects Grid** - Responsive project showcase with hover effects, tech tags, and live demo links
- **📧 Contact Form** - Fully functional contact form with local storage auto-save (data persists across refreshes)
- **📱 Fully Responsive** - Mobile-first design that works perfectly on all devices (mobile, tablet, desktop)
- **🎨 Modern UI** - Glass morphism design with gradient accents and smooth animations
- **💾 Local Storage** - Form data automatically saved to browser local storage
- **⚡ Fast Performance** - Built with Vite for lightning-fast development and production builds

## 🛠️ Tech Stack

- **React 18** - UI Library
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Local Storage API** - Client-side data persistence
- **CSS Animations** - Custom keyframe animations

## 📁 Project Structure
portfolio-website/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── .gitignore
├── src/
│ ├── main.jsx # Entry point
│ ├── App.jsx # Root component
│ ├── index.css # Global styles & Tailwind
│ ├── assets/ # Static assets
│ │ └── logo.svg
│ ├── components/
│ │ ├── Navbar.jsx # Responsive navigation
│ │ ├── Hero.jsx # Hero section with animations
│ │ ├── Skills.jsx # Skills with animated progress bars
│ │ ├── Projects.jsx # Projects grid showcase
│ │ └── Contact.jsx # Contact form with local storage
│ ├── hooks/
│ │ └── useLocalStorage.js # Custom localStorage hook
│ └── data/
│ └── portfolioData.js # Projects & skills data
└── public/
└── vite.svg

text

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/portfolio-website.git
cd portfolio-website
Install dependencies

bash
npm install
Start development server

bash
npm run dev
Build for production

bash
npm run build
Preview production build

bash
npm run preview
The development server will run at http://localhost:3000

🎨 Customization
Update Personal Information
Edit src/data/portfolioData.js:

javascript
// Update skills data
export const skillsData = [
  { name: "React.js", level: 95, icon: "⚛️", color: "from-cyan-400 to-blue-500" },
  // Add your skills here
];

// Update projects data
export const projectsData = [
  {
    id: 1,
    title: "Your Project Title",
    description: "Project description",
    tech: ["Tech1", "Tech2"],
    image: "image-url",
    github: "#",
    demo: "#",
    year: "2024"
  },
  // Add your projects here
];
Update Contact Information
Modify the contact details in src/components/Contact.jsx:

jsx
// Update email, phone, and social links
<div>
  <p className="text-gray-400">your.email@example.com</p>
</div>
Change Theme Colors
Update gradient colors in tailwind.config.js and component files:

javascript
// In tailwind.config.js
extend: {
  colors: {
    // Add custom colors
  }
}
Modify Animations
Adjust animation settings in tailwind.config.js under keyframes and animation:

javascript
animation: {
  'float': 'float 3s ease-in-out infinite',
  'glow': 'glow 2s ease-in-out infinite',
}
📱 Responsive Breakpoints
The website is fully responsive with breakpoints:

Mobile: < 768px

Tablet: 768px - 1024px

Desktop: > 1024px

💾 Local Storage Feature
The contact form automatically saves your input data to browser local storage. This means:

Form data persists after page refresh

Data remains until form is submitted or manually cleared

Useful for users who accidentally close the browser

🔧 Available Scripts
Command	Description
npm run dev	Start development server
npm run build	Build for production
npm run preview	Preview production build locally
🌐 Browser Support
Chrome (latest)

Firefox (latest)

Safari (latest)

Edge (latest)

Opera (latest)

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

Fork the project

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📧 Contact
Your Name - @yourtwitter - email@example.com

Project Link: https://github.com/yourusername/portfolio-website

🙏 Acknowledgments
React

Vite

Tailwind CSS

Unsplash for project images

Google Fonts

🎯 Future Enhancements
Dark/Light theme toggle

Blog section integration

Backend API integration for contact form

SEO optimization

Performance monitoring

Unit tests with Jest

CI/CD pipeline setup

⭐️ Star this repository if you find it helpful!

Made with ❤️ by [Your Name]