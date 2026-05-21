# Sailor Landing Page

The marketing website for **Sailor** — an AI-powered fashion avatar generator.

## 🎨 Overview

This is the public-facing landing page for Sailor, showcasing:
- **Hero Section**: Brand positioning and value proposition
- **How It Works**: 3-step workflow (Upload → Build → Generate)
- **Live Playground**: Interactive preset switching
- **Community**: User-generated content and cultural moments
- **Digital Identity**: The philosophy behind Sailor
- **#FruitWalkFashion**: Community challenges and surreal fashion culture

## 🚀 Tech Stack

- **Framework**: Next.js 14+ with React 18+
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Deployment**: Vercel (recommended)
- **Language**: TypeScript

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/chief-kachi/sailor-landing.git
cd sailor-landing

# Install dependencies
npm install

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
sailor-landing/
├── app/
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Landing page
│   └── globals.css          # Global styles
├── components/
│   └── SailorWebsite.tsx     # Main landing component
├── public/
│   └── images/              # Brand assets
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── next.config.js
└── .env.local.example
```

## 🎯 Sections

1. **Navbar** - Fixed navigation with waitlist CTA
2. **Hero** - Brand positioning + animated avatar preview
3. **How It Works** - 3-step workflow with animations
4. **Playground** - Interactive preset switcher
5. **Brand Wall** - Featured brand logos (animated)
6. **Digital Identity** - Philosophy quote section
7. **#FruitWalkFashion** - Community challenge showcase
8. **App Preview** - Future interface mockups
9. **Community** - User-generated avatars gallery
10. **CTA** - Final waitlist + brand demo buttons
11. **Footer** - Links and branding

## 🔗 Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SAILOR_APP_URL=http://localhost:5173  # SvelteKit MVP app
```

## 📋 Sections Details

### How It Works
- **Upload Face**: "AI scanning technology maps facial geometry with cinematic precision."
- **Build Outfit**: "Layer textures, silhouettes, accessories, and aesthetics instantly."
- **Generate Avatar**: "Transform prompts into editorial-level digital fashion portraits."

### Playground Presets
- Tokyo Streetwear
- Cyber Couture
- Noir Minimalist
- Futuristic Athlete
- Avant-Garde Editorial

## 🚢 Deployment

### Vercel (Recommended)

```bash
npm i -g vercel
vercel
```

### Manual Deployment

```bash
npm run build
npm run start
```

## 📊 Analytics

Connect your analytics provider:
- Vercel Analytics (built-in)
- Google Analytics 4
- Mixpanel
- Segment

## 🎬 Related Projects

- **[Sailor MVP App](https://github.com/chief-kachi/sailor-app)** - The 3-step avatar generator (SvelteKit)

## 📝 Development

### Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
```

### Styling

Uses Tailwind CSS with custom configuration for:
- Dark theme optimized
- Custom gradient backgrounds
- Glassmorphism effects
- Responsive typography scaling

## 🔄 CI/CD

Automatic deployment to Vercel on push to main branch.

## 📄 License

MIT License

---

**Last Updated**: 2026-05-20  
**Status**: MVP Landing Page  
**Maintainer**: @chief-kachi
