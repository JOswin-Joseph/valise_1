# Rhythms of Frames - 2025 Film Festival Website

A fully responsive, production-ready website for the ROF Film Festival, broken down into a clean, maintainable project structure.

## 📊 Project Statistics

- **Total Files Created**: 21
- **Components**: 12
- **Pages**: 3
- **Custom Hooks**: 2
- **Utils**: 1
- **Styles**: 1
- **Core Files**: 2 (App.jsx, main.jsx)

## 🗂️ Project Structure

```
src/
├── components/           # 12 reusable UI components
│   ├── AwardsAndGuidelines.jsx
│   ├── BenefitCard.jsx
│   ├── CategoryCard.jsx
│   ├── ChatWindow.jsx
│   ├── CountdownTimer.jsx
│   ├── CTAButton.jsx
│   ├── FloatingChatBot.jsx
│   ├── FloatingWhatsApp.jsx
│   ├── Footer.jsx
│   ├── Header.jsx
│   ├── InfoBox.jsx
│   └── LoadingScreen.jsx
│
├── hooks/               # 2 custom React hooks
│   ├── useCountdown.js
│   └── useScrollReveal.js
│
├── pages/               # 3 page components
│   ├── Home.jsx
│   ├── Register.jsx
│   └── ThankYou.jsx
│
├── styles/              # Global styles
│   └── CustomStyles.jsx
│
├── utils/               # Constants & config
│   └── constants.js
│
├── App.jsx              # Main app router
└── main.jsx             # Entry point
```

## 🎨 Features

### Core Features
- ✅ Responsive design (mobile-first)
- ✅ Loading screen animation
- ✅ Smooth scroll navigation
- ✅ Live countdown timer
- ✅ Scroll-based animations
- ✅ Interactive AI chatbot
- ✅ Floating WhatsApp contact
- ✅ Google Form integration
- ✅ Payment gateway integration

### Pages
1. **Home** - Full landing page with all sections
2. **Register** - Application form + payment
3. **Thank You** - Confirmation page

### Components Breakdown
- **Layout**: Header, Footer
- **Interactive**: ChatWindow, FloatingChatBot, FloatingWhatsApp
- **Display Cards**: CategoryCard, BenefitCard, InfoBox
- **Functional**: CountdownTimer, LoadingScreen, CTAButton
- **Sections**: AwardsAndGuidelines

## 🚀 Getting Started

### Installation
```bash
npm install
```

### Development
```bash
npm run dev
```

### Build
```bash
npm run build
```

### Preview Build
```bash
npm run preview
```

## 🎯 Tech Stack

- **React 18** - UI Framework
- **Vite** - Build Tool
- **Tailwind CSS** - Styling
- **@react-spring/web** - Animations
- **Lucide React** - Icons

## 🎨 Design System

### Colors
- **Primary Blue**: #004D99 (Navy)
- **Gold**: #FFD700 (Accent)
- **Soft Blue**: #E6F0FF (Backgrounds)
- **Light Base**: #F8F8F8 (Page BG)
- **Text**: #333333 (Dark Gray)

### Fonts
- **Headings**: Montserrat (Bold/Black)
- **Body**: Inter (Regular/Medium)

### Animations
- Scroll reveal (fade + slide up)
- Countdown timer
- Loading screen bounce
- Card hover effects
- Button transitions
- Floating icon pulse

## 📝 Key Files

### Configuration
- **constants.js** - All event details, links, data arrays
- **CustomStyles.jsx** - Global CSS and theme

### Routing
- **App.jsx** - Simple client-side router

### Entry Point
- **main.jsx** - React DOM rendering

## 🔧 Customization Guide

### Update Event Information
Edit `/src/utils/constants.js`:
```javascript
export const EVENT_NAME = "Your Event Name";
export const EVENT_DATE = "Your Date";
// ... etc
```

### Add New Page
1. Create file in `/src/pages/YourPage.jsx`
2. Import in `/src/App.jsx`
3. Add route in `renderPage()` function

### Add New Component
1. Create file in `/src/components/YourComponent.jsx`
2. Import where needed
3. Follow existing patterns

### Modify Styles
- Global styles: `/src/styles/CustomStyles.jsx`
- Component styles: Tailwind classes in JSX

## 📚 Documentation

- **PROJECT_STRUCTURE.md** - Detailed folder structure
- **COMPONENTS_GUIDE.md** - Complete component reference

## ✨ Best Practices

- ✅ Component-based architecture
- ✅ Single responsibility principle
- ✅ Reusable components
- ✅ Centralized configuration
- ✅ Custom hooks for logic separation
- ✅ Consistent naming conventions
- ✅ Clear folder organization
- ✅ No TypeScript (pure JSX)

## 🎬 Original Code

The original monolithic code has been broken down from a single 800+ line file into:
- **21 organized files**
- **5 logical folders**
- **Clean separation of concerns**
- **Maintainable and scalable structure**

## 📧 Contact

For questions about the festival: contact@rofilms.in

## 📄 License

All rights reserved © 2025 Jogi & SM Tech Film Productions

---

**Note**: All files use `.jsx` extension (not `.tsx`). This is a pure JavaScript + JSX project without TypeScript.
