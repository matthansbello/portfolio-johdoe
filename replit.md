# Portfolio Website

## Overview
A modern, responsive single-page portfolio website built with React, Vite, and Tailwind CSS. Features a professional design with smooth scrolling, mobile-responsive navigation, and a validated contact form.

## Project Structure
- **Frontend**: React with TypeScript, Vite, Tailwind CSS, Shadcn UI components
- **Stack**: Fullstack JavaScript template with Express backend (minimal backend usage for this static portfolio)
- **Styling**: Tailwind CSS with custom design tokens, Inter font family
- **Components**: Shadcn UI (Button, Card, Badge, Input, Textarea, Sheet)

## Features

### Navigation
- Sticky header with backdrop blur effect
- Desktop navigation with smooth-scroll links
- Mobile hamburger menu using Shadcn Sheet component
- Responsive breakpoints (hidden on mobile, visible on md+)

### Hero Section
- Full-viewport background image with gradient overlay
- Large typography with Inter font (6xl-8xl sizes)
- Professional tagline and introduction
- Call-to-action button with smooth scroll to contact section

### Projects Section
- Responsive 3-column grid (stacks on mobile)
- Project cards with:
  - 16:9 aspect ratio thumbnail images
  - Title, description, and technology badges
  - "View Project" text links with hover effects
- Hover shadow transitions on cards

### Contact Section
- Validated contact form with:
  - Name, email, and message fields
  - Client-side validation with error messages
  - Success state with animation
  - Proper accessibility labels
- Form resets after successful submission

### Footer
- Social media links (GitHub, LinkedIn, Email)
- Copyright information
- Responsive layout

## Design System
- **Color Scheme**: Professional blue primary (#217BDC), neutral grays
- **Typography**: Inter font family with clear hierarchy
- **Spacing**: Consistent padding/margins (py-20 md:py-32 for sections)
- **Components**: All using Shadcn UI for consistency
- **Responsive**: Mobile-first approach with md/lg breakpoints

## Recent Changes (Nov 7, 2024)
- Initial portfolio implementation with all sections
- Added sticky navigation with mobile hamburger menu
- Generated hero background and project thumbnail images
- Implemented contact form validation
- Configured Inter font and design tokens
- Added SEO meta tags and Open Graph tags

## SEO Implementation
- Unique page title: "John Doe - Web Developer Portfolio"
- Meta description for search engines
- Open Graph tags for social media sharing

## Development
- Run `npm run dev` to start the development server
- Frontend served on port 5000
- Hot reload enabled via Vite

## User Preferences
- Professional, clean design aesthetic
- Modern web development portfolio
- Full responsiveness required
- Smooth, intuitive user experience
