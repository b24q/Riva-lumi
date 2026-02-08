# Luxury Resort Booking - Educational Codebase

This is a **production-quality, beginner-friendly codebase** designed to teach modern React development. Every component includes detailed comments explaining not just *what* the code does, but *why* it's structured that way.

## Quick Start

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Open in browser
# http://localhost:3000
```

## Language Support

Click the **"EN"** button in the top-right navigation to toggle between English and Arabic. The entire interface switches with RTL (right-to-left) support for Arabic.

## Project Structure

```
client/src/
├── components/          # Reusable UI building blocks
│   ├── Navigation.tsx   # Top bar with language switcher
│   ├── Hero.tsx         # Large banner with CTA
│   ├── ResortCard.tsx   # Individual resort display
│   ├── FeaturedResorts.tsx  # Grid with filters
│   ├── FilterPanel.tsx  # Amenity/price/rating filters
│   ├── Footer.tsx       # Bottom section
│   ├── WhyChooseUs.tsx  # Trust-building section
│   └── Testimonials.tsx # Guest reviews carousel
│
├── pages/               # Full-page components
│   ├── Home.tsx         # Main landing page
│   ├── PropertyDetails.tsx  # Resort details modal
│   └── BookingFlow.tsx  # Multi-step booking
│
├── contexts/            # Global state management
│   └── LanguageContext.tsx  # Language/RTL handling
│
├── lib/                 # Utilities and data
│   ├── resorts.ts       # Resort data
│   ├── translations.ts  # EN/AR strings
│   └── amenities.ts     # Amenity definitions
│
└── index.css            # Global styles & design tokens
```

## Key Learning Areas

### 1. React Fundamentals

**Components** - Reusable pieces of UI
- `Hero.tsx`: Simple display component
- `ResortCard.tsx`: Component with props and state

**Props** - Data passed from parent to child
- See `ResortCard.tsx` for `ResortCardProps` interface
- Shows how to pass data and callbacks

**State** - Data that changes and triggers re-renders
- `Navigation.tsx`: `isSticky` state for scroll behavior
- `PropertyDetails.tsx`: Multiple state variables for form

**Hooks** - Functions that let you use React features
- `useState`: Manage component state
- `useEffect`: Side effects (scroll listeners, localStorage)
- `useContext`: Access global state (language)

### 2. React Patterns

**Conditional Rendering** - Show/hide elements based on conditions
```tsx
{isArabic && <div>Arabic content</div>}
{amenities.length > 3 && <span>+{amenities.length - 3}</span>}
```

**Array Mapping** - Display lists of items
```tsx
{resorts.map((resort) => (
  <ResortCard key={resort.id} resort={resort} />
))}
```

**Event Handling** - Respond to user interactions
```tsx
onClick={() => toggleLanguage()}
onChange={(e) => setCheckIn(e.target.value)}
```

**Callbacks** - Parent-child communication
```tsx
<ResortCard onViewDetails={(resort) => handleViewDetails(resort)} />
```

### 3. Context API

**Global State Without Prop Drilling**
- `LanguageContext.tsx`: Provides language everywhere
- No need to pass `language` through many component levels
- Any component can call `useLanguage()` hook

**How It Works**:
1. Wrap app in `<LanguageProvider>`
2. Any child component calls `useLanguage()`
3. Returns language utilities: `t()`, `toggleLanguage()`, etc.
4. When language changes, all components re-render

### 4. Styling with Tailwind CSS

**Utility-First Approach**
- Small, single-purpose classes
- Compose them to build designs
- Example: `flex items-center justify-between gap-4`

**Responsive Design**
- Mobile-first: design for small screens first
- Breakpoints: `sm:`, `md:`, `lg:`, `xl:`
- Example: `hidden md:flex` (hidden on mobile, shown on medium+)

**RTL Support**
- Tailwind automatically handles RTL
- Use `start`/`end` instead of `left`/`right`
- Example: `start-4` becomes `right-4` in RTL

### 5. Internationalization (i18n)

**Translation System**
- All strings in `lib/translations.ts`
- Organized by section: `nav`, `hero`, `resort`, etc.
- Use `t('nav.home')` to get translated string

**Adding New Language**:
1. Add language to `translations.ts`
2. Update `Language` type
3. Update `LanguageContext` if needed

### 6. Animations

**Framer Motion**
- Smooth, performant animations
- Example: `ResortCard.tsx` entrance animation
- Makes UI feel alive and polished

## Code Comments Philosophy

Every file includes:

1. **File Purpose** - What does this file do?
2. **Component Purpose** - What does this component display?
3. **Props Explanation** - What data does it receive?
4. **State Explanation** - What state does it manage?
5. **React Concepts** - Explain hooks and patterns used
6. **Implementation Details** - How does it work?
7. **Why Decisions** - Why structured this way?

Comments explain **WHY**, not **WHAT**. The code shows what it does.

## Learning Path

### Beginner
1. Read `Hero.tsx` - Simple display component
2. Read `Navigation.tsx` - Component with state
3. Read `LanguageContext.tsx` - Context API
4. Try: Add a new translation key

### Intermediate
1. Read `ResortCard.tsx` - Props and callbacks
2. Read `PropertyDetails.tsx` - Complex state management
3. Read `FeaturedResorts.tsx` - Filtering logic
4. Try: Add a new filter option

### Advanced
1. Read `App.tsx` - Routing and state management
2. Understand data flow from user interaction to UI update
3. Try: Add a new page or feature

## Common Questions

**Q: Why use Context instead of props?**
A: Context avoids "prop drilling" - passing data through many levels. Language is needed everywhere, so Context is perfect.

**Q: Why Tailwind instead of CSS?**
A: Tailwind is faster to develop with, ensures consistency, and is easier to maintain. Utilities compose well.

**Q: Why Framer Motion for animations?**
A: Smooth animations improve UX. Framer Motion makes them easy and performant.

**Q: How do I add a new resort?**
A: Edit `lib/resorts.ts` and add to the `resorts` array. It will appear automatically.

**Q: How do I change colors?**
A: Edit CSS variables in `index.css`. All colors reference these variables.

## Best Practices Demonstrated

1. **Single Responsibility** - Each component does one thing
2. **Descriptive Names** - `toggleLanguage` is clear, `toggle()` is not
3. **Type Safety** - TypeScript catches errors early
4. **Accessibility** - ARIA labels, semantic HTML, keyboard support
5. **Performance** - Proper dependency arrays, memoization
6. **Reusability** - Components accept props, not hardcoded data
7. **Documentation** - Comments explain decisions

## Resources

- **React Docs**: https://react.dev
- **Tailwind CSS**: https://tailwindcss.com
- **TypeScript**: https://www.typescriptlang.org
- **Framer Motion**: https://www.framer.com/motion
- **Lucide Icons**: https://lucide.dev

## Next Steps

1. **Understand the architecture** - Read `CODEBASE_GUIDE.md`
2. **Study components** - Start with `Hero.tsx`, then `ResortCard.tsx`
3. **Try modifications** - Change colors, add translations, adjust layout
4. **Build features** - Add new components following existing patterns
5. **Deploy** - Use the Publish button in Manus UI

## Questions?

Each component has extensive comments. If something is unclear:
1. Read the comments in that file
2. Check `CODEBASE_GUIDE.md` for concepts
3. Look at similar components for patterns
4. Check React docs for specific features

---

**This codebase is designed to teach. Every decision is intentional, every comment is educational.**

Happy learning! 🚀
