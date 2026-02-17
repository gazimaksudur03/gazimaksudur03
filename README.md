# Gazi Maksudur Rahman - Portfolio Website

A modern, responsive portfolio website showcasing my journey as a Jr. Software Engineer. Built with React, featuring a comprehensive display of projects, skills, certifications, and achievements.

## About Me

I'm Gazi Maksudur Rahman, a Jr. Software Engineer based in Sylhet, Bangladesh. I specialize in full-stack web development with a focus on the MERN stack, and I'm passionate about building scalable, user-friendly applications. My experience spans fintech systems, agricultural e-commerce platforms, and authentication-driven applications.

## Features

- **Responsive Design**: Fully responsive layout optimized for all devices
- **Dynamic Sections**: Interactive sections including About, Skills, Services, Projects, Certifications, Education, and Achievements
- **Contact Form**: Integrated contact form using EmailJS for seamless communication
- **Project Showcase**: Detailed display of real-world projects with live demos and source code links
- **Modern UI/UX**: Built with Tailwind CSS and DaisyUI for a clean, professional appearance
- **Type Animation**: Engaging typewriter effect on the banner
- **Theme Support**: Light/dark theme toggle capability
- **Firebase Hosting**: Deployed and hosted on Firebase for optimal performance

## Technology Stack

### Frontend
- **React 18.3.1**: Modern UI library with hooks and functional components
- **React Router DOM 6.24.0**: Client-side routing
- **Vite 5.3.1**: Next-generation frontend tooling
- **Tailwind CSS 3.4.4**: Utility-first CSS framework
- **DaisyUI 4.12.10**: Component library for Tailwind CSS
- **React Icons 5.2.1**: Popular icon library
- **React Simple Typewriter 5.0.1**: Typewriter animation effect

### Backend Services
- **Firebase 10.12.2**: Backend services and hosting
- **EmailJS 4.4.1**: Email service integration

### Development Tools
- **ESLint**: Code linting and quality assurance
- **PostCSS & Autoprefixer**: CSS processing
- **Firebase Tools**: Deployment automation

## Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/gazimaksudur03/gazimaksudur03.git
cd gazimaksudur03
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file:
```bash
cp .env.example .env
```

4. Configure environment variables in `.env`:
```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

## Usage

### Development Mode
Start the development server with hot module replacement:
```bash
npm run dev
```
The application will be available at `http://localhost:5173`

### Build for Production
Create an optimized production build:
```bash
npm run build
```

### Preview Production Build
Preview the production build locally:
```bash
npm run preview
```

### Code Linting
Run ESLint to check code quality:
```bash
npm run lint
```

## Deployment

The project is configured for Firebase Hosting:

1. Build and deploy to Firebase:
```bash
npm run deploy
```

2. Or deploy manually:
```bash
npm run build
npx firebase-tools deploy
```

## Project Structure

```
gazimaksudur03/
├── public/              # Static assets
├── src/
│   ├── assets/          # Images and media files
│   ├── components/      # Reusable React components
│   ├── constants/       # Application constants and data
│   ├── layout/          # Layout components
│   ├── pages/           # Page components
│   │   ├── Home/        # Home page sections
│   │   ├── Authentication/
│   │   ├── ErrorPage/
│   │   └── UpdatePortfolio/
│   ├── providers/       # Context providers
│   ├── routes/          # Route configurations
│   ├── shared/          # Shared utilities
│   ├── index.css        # Global styles
│   └── main.jsx         # Application entry point
├── .firebase/           # Firebase configuration
├── firebase.json        # Firebase hosting config
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── tailwind.config.js   # Tailwind CSS configuration
└── vite.config.js       # Vite configuration
```

## Key Highlights

- **MERN Stack Expertise**: Hands-on experience with fintech systems, agricultural e-commerce, and authentication-driven applications
- **Modern Technologies**: Focus on Next.js, Redux, and AWS for scalable solutions
- **Collaborative Approach**: Experience in requirement analysis, UI/UX decisions, and team collaboration
- **Continuous Learning**: Actively expanding skills in AWS, Next.js, Redux, and modern web technologies
- **Professional Focus**: Career-focused, disciplined, and ready for new challenges in fintech, agri-tech, and scalable systems

## Contact

- **Name**: Gazi Maksudur Rahman
- **Title**: Jr. Software Engineer
- **Location**: Sylhet, Bangladesh
- **Resume**: [View Resume](https://drive.google.com/file/d/1-AoHayQihlWRG17EFwtaeCt7q30zsTQt/view?usp=sharing)

## License

This project is a personal portfolio website. All rights reserved.

---

Built with passion and dedication by Gazi Maksudur Rahman