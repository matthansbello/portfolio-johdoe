# Portfolio Website Design Guidelines

## Design Approach
**Selected Approach:** Reference-Based - Drawing inspiration from modern portfolio sites like Vercel's templates and Linear's clean aesthetic, emphasizing bold typography, generous spacing, and professional minimalism.

**Key Principles:**
- Typography-led design with strong hierarchy
- Generous negative space to showcase content
- Subtle, purposeful interactions
- Professional but approachable feel

## Typography System

**Font Stack:**
- Primary: Inter (Google Fonts) - Headings and UI
- Secondary: System font stack for body text

**Hierarchy:**
- Hero Name: text-6xl md:text-7xl lg:text-8xl, font-bold, tracking-tight
- Hero Title: text-2xl md:text-3xl, font-medium
- Section Headings: text-4xl md:text-5xl, font-bold
- Project Titles: text-xl md:text-2xl, font-semibold
- Body Text: text-base md:text-lg, leading-relaxed
- Small Text (badges): text-sm, font-medium

## Layout System

**Spacing Primitives:** Use Tailwind units of 4, 8, 12, 16, 20, 24, 32
- Section padding: py-20 md:py-32
- Container max-width: max-w-6xl mx-auto px-6
- Component gaps: gap-8 to gap-12
- Card padding: p-6 to p-8

**Grid Structure:**
- Projects: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Consistent 8-unit gutters between cards

## Component Specifications

### Hero Section
Full viewport height (min-h-screen) with vertical centering, maximum impact with minimal elements. Large hero image as backdrop (see Images section).

**Layout:**
- Centered content (flex flex-col items-center justify-center)
- Name and title stacked with 4-unit gap
- Tagline with max-w-2xl constraint, centered text
- CTA button positioned 12 units below tagline
- Semi-transparent overlay on hero image for text readability

### Projects Section
Clean card-based layout with hover elevation effect.

**Card Design:**
- Border with subtle shadow (border rounded-xl shadow-sm)
- Hover state: Slight lift (hover:shadow-lg transition-shadow)
- Internal padding: p-6 to p-8
- Technology badges: Inline flex wrap with 2-unit gaps, rounded-full pills with padding px-3 py-1
- "View Project" link styled as text link with arrow, not button (cleaner aesthetic)
- Each card maintains consistent height with flex-col structure

### Contact Section
Contained width form (max-w-2xl) centered on page.

**Form Design:**
- Input fields: Full width with border, rounded corners (rounded-lg), padding p-3
- Focus states: Ring effect (focus:ring-2 focus:ring-offset-2)
- Textarea: Minimum height of 32 units (min-h-32)
- Labels: Above inputs, font-medium, 2-unit margin below
- Submit button: Full-width on mobile, auto width on desktop, generous padding (px-8 py-3)
- Form spacing: 6-unit gaps between fields

### Navigation
Fixed header bar at top with smooth scroll links.

**Structure:**
- Sticky positioning (sticky top-0 z-50)
- Backdrop blur for elegance (backdrop-blur-md)
- Logo/name on left, section links on right
- Mobile: Hamburger menu

## Animations
Minimal, purposeful animations only:
- Smooth scroll behavior (CSS scroll-behavior: smooth)
- Card hover transforms (subtle scale or shadow)
- Form focus states
- NO scroll-triggered animations, parallax, or complex transitions

## Images

**Hero Image:**
Large, professional hero background image spanning full viewport width and height. Use a gradient overlay (dark gradient from bottom) to ensure text readability. Image should be high-quality, possibly abstract or workspace-related.

**Project Cards:**
Each project card includes a project thumbnail/preview image at the top (aspect-ratio-video or 16:9), followed by text content below.

**CTA Button on Hero:**
Button should have blurred background (backdrop-blur-sm bg-white/10) to stand against the hero image while maintaining visibility.

## Responsive Behavior
- Mobile-first approach
- Hero text scales down significantly on mobile
- Projects stack to single column below md breakpoint
- Form maintains max-width but adapts padding
- Navigation collapses to hamburger on mobile

## Professional Polish
- Consistent border radius (rounded-lg for cards, rounded-full for badges)
- Unified shadow system (shadow-sm, shadow-lg for hovers)
- Ample line-height for readability (leading-relaxed)
- Strategic use of font weights for hierarchy
- Clean, accessible form validation styling (red borders for errors, green for success)