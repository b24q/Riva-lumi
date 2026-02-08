# Luxury Resort Booking - Codebase Learning Guide

## Overview

This is a **production-quality, educational codebase** designed to teach modern React development patterns. Every component is thoroughly documented with beginner-friendly explanations.

---

## Project Structure

```
client/src/
├── components/          # Reusable UI components
│   ├── Navigation.tsx   # Top navigation bar with language switcher
│   ├── Hero.tsx         # Large banner section at top
│   ├── ResortCard.tsx   # Individual resort display card
│   ├── FeaturedResorts.tsx  # Grid of resorts with filters
│   ├── FilterPanel.tsx  # Filtering UI for amenities/price/rating
│   ├── Footer.tsx       # Bottom section with links
│   ├── WhyChooseUs.tsx  # Trust-building section
│   └── Testimonials.tsx # Guest reviews carousel
│
├── pages/               # Full-page components (routes)
│   ├── Home.tsx         # Main landing page
│   ├── PropertyDetails.tsx  # Resort details modal
│   └── BookingFlow.tsx  # Multi-step booking process
│
├── contexts/            # React Context for global state
│   └── LanguageContext.tsx  # Language/translation management
│
├── lib/                 # Utility functions and data
│   ├── resorts.ts       # Resort data and types
│   ├── translations.ts  # All text strings (EN/AR)
│   └── amenities.ts     # Amenity definitions
│
├── App.tsx              # Main app component with routing
├── main.tsx             # React entry point
└── index.css            # Global styles and design tokens
```

---

## Key Concepts Explained

### 1. **React Components**
- **What**: Reusable pieces of UI
- **Why**: Makes code modular and maintainable
- **Example**: `ResortCard.tsx` is a component that displays one resort

### 2. **Props**
- **What**: Data passed from parent to child component
- **Why**: Allows components to be reusable with different data
- **Example**: `<ResortCard resort={resortData} onViewDetails={handleClick} />`

### 3. **State (useState)**
- **What**: Data that can change and trigger re-renders
- **Why**: Lets components respond to user interactions
- **Example**: `const [language, setLanguage] = useState('en')`

### 4. **Effects (useEffect)**
- **What**: Side effects that run after render
- **Why**: For API calls, localStorage, event listeners
- **Example**: Loading saved language preference on app start

### 5. **Context (useContext)**
- **What**: Global state without prop drilling
- **Why**: Avoids passing props through many levels
- **Example**: Language is available everywhere via `useLanguage()`

### 6. **Conditional Rendering**
- **What**: Showing/hiding elements based on conditions
- **Why**: Different UI for different states
- **Example**: Show Arabic text if `isArabic` is true

### 7. **Event Handlers**
- **What**: Functions that run when user interacts
- **Why**: Respond to clicks, form submissions, etc.
- **Example**: `onClick={() => toggleLanguage()}`

---

## Component Deep Dive

### Navigation Component (`Navigation.tsx`)

**Purpose**: Top bar visible on every page

**Key Features**:
- Sticky behavior (stays at top when scrolling)
- Language switcher with globe icon
- Responsive (hides some links on mobile)

**React Patterns Used**:
- `useState` for tracking scroll position
- `useEffect` for scroll event listener
- `useLanguage` hook for translations

**How It Works**:
1. Component renders with `isSticky = false`
2. User scrolls → scroll event fires
3. If scrolled > 50px, `setIsSticky(true)`
4. Component re-renders with background
5. When component unmounts, event listener is cleaned up

### ResortCard Component (`ResortCard.tsx`)

**Purpose**: Display a single resort in a card format

**Key Features**:
- Image with hover effects
- Free Lumi tickets badge
- Star rating display
- Amenity chips
- Price and View Details button
- Entire card is clickable (hidden feature)

**React Patterns Used**:
- `useState` for hover state
- `motion` from Framer Motion for animations
- Props to receive resort data and callback

**Props Explained**:
```tsx
interface ResortCardProps {
  resort: Resort;           // The resort data to display
  onViewDetails: (resort: Resort) => void;  // Callback when clicked
}
```

### PropertyDetails Component (`PropertyDetails.tsx`)

**Purpose**: Modal showing full resort information and booking form

**Key Features**:
- Image carousel with thumbnails
- Quick date selection (Today/Tomorrow/Custom)
- Resort capacity display
- Payment method selection with icons
- Price breakdown with taxes
- Sticky booking sidebar

**React Patterns Used**:
- `useState` for managing form state
- Multiple state variables for different concerns
- Conditional rendering for custom date inputs
- Framer Motion for entrance animation

**State Management**:
```tsx
const [dateMode, setDateMode] = useState('today');    // Which date option selected
const [checkIn, setCheckIn] = useState('');           // Check-in date
const [checkOut, setCheckOut] = useState('');         // Check-out date
const [selectedPayment, setSelectedPayment] = useState('apple-pay');  // Payment method
```

### LanguageContext (`LanguageContext.tsx`)

**Purpose**: Manage language globally without prop drilling

**Key Concepts**:
- **Context**: Container for shared data
- **Provider**: Component that makes context available
- **Hook**: `useLanguage()` to access context

**How It Works**:
1. App wrapped in `<LanguageProvider>`
2. Any component can call `useLanguage()`
3. Returns: `{ language, isArabic, direction, t(), toggleLanguage() }`
4. When language changes, all components re-render with new translations

**RTL Support**:
```tsx
// Sets HTML direction for Arabic
document.documentElement.dir = language === 'ar' ? 'rtl' : 'ltr';
```

---

## Styling Approach

### Tailwind CSS
- **Utility-first**: Use small, single-purpose classes
- **Example**: `flex items-center gap-4` instead of custom CSS

### Design Tokens
- Colors defined in `index.css` as CSS variables
- Ensures consistency across app
- Easy to change theme globally

### Responsive Design
- Mobile-first approach
- `hidden md:flex` means hidden on mobile, shown on medium+ screens
- Breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)

### RTL Handling
- Tailwind automatically handles RTL with `dir="rtl"`
- Use `start`/`end` instead of `left`/`right` for RTL compatibility
- Example: `ml-4` becomes `mr-4` in RTL

---

## Data Flow Example: Booking a Resort

1. **User clicks resort card** → `ResortCard` calls `onViewDetails(resort)`
2. **Parent component receives click** → Sets `selectedResort` state
3. **PropertyDetails modal opens** → Receives resort as prop
4. **User selects dates** → Updates `checkIn` and `checkOut` state
5. **User selects payment** → Updates `selectedPayment` state
6. **User clicks "Continue"** → Calls `onBooking(resort)` callback
7. **Parent handles booking** → Could send to backend or show confirmation

---

## Common Patterns

### Translation Usage
```tsx
const { t } = useLanguage();
return <h1>{t('nav.home')}</h1>;  // Returns "Home" or "الرئيسية"
```

### Conditional Rendering
```tsx
{isArabic && <div>Arabic content</div>}
{!isArabic && <div>English content</div>}
```

### Event Handling
```tsx
const handleClick = () => {
  setLanguage(language === 'en' ? 'ar' : 'en');
};
return <button onClick={handleClick}>Switch</button>;
```

### Mapping Lists
```tsx
{resorts.map((resort) => (
  <ResortCard key={resort.id} resort={resort} />
))}
```

---

## Best Practices Used

1. **Single Responsibility**: Each component does one thing
2. **Descriptive Names**: `toggleLanguage` is clear, `toggle()` is not
3. **Comments**: Explain WHY, not WHAT (code shows what)
4. **Type Safety**: TypeScript catches errors early
5. **Accessibility**: ARIA labels, semantic HTML
6. **Performance**: Memoization, proper dependency arrays
7. **Reusability**: Components accept props, not hardcoded data

---

## How to Extend This Codebase

### Add a New Feature
1. Create component in `components/` or `pages/`
2. Add translations to `lib/translations.ts`
3. Import and use in parent component
4. Add comprehensive comments

### Add a New Language
1. Add translations to `lib/translations.ts`
2. Update `Language` type to include new language
3. Update `LanguageContext` logic if needed

### Change Styling
1. Modify Tailwind classes in components
2. Or update CSS variables in `index.css` for global changes

---

## Learning Resources

- **React Docs**: https://react.dev
- **Tailwind CSS**: https://tailwindcss.com
- **TypeScript**: https://www.typescriptlang.org
- **Framer Motion**: https://www.framer.com/motion

---

## Questions to Ask Yourself

When reading code:
1. What does this component display?
2. What state does it manage?
3. What props does it receive?
4. How does it communicate with parents?
5. What happens when user interacts?

---

**Happy Learning! This codebase is designed to teach, not just work.**
