# CampusBite - Complete Source Code Index

## 📋 File Organization

This document provides a complete reference to all source files and their purposes.

---

## 🎨 Design System Files

### 1. **app/globals.css**
Main stylesheet with design tokens and global styles.

**Key Features:**
- Color variables (Coral, Navy, Cream)
- Font imports (Fraunces, Plus Jakarta Sans)
- Tailwind directives
- Global animations
- Dark mode variables

**When to Edit:**
- Change brand colors
- Add global styles
- Modify animations

---

## 📄 Page Files (app/)

### 2. **app/layout.tsx**
Root layout component wrapping all pages.

**Contains:**
- HTML structure
- Font configuration
- Auth provider wrapper
- Metadata setup

**When to Edit:**
- Add global providers
- Change page title/description
- Add analytics

### 3. **app/page.tsx**
Home page landing.

**Imports:**
- Hero component
- Featured restaurants section
- Testimonials section
- CTA section

**When to Edit:**
- Change home page sections
- Modify hero text/images

### 4. **app/restaurants/page.tsx**
Restaurant directory listing page.

**Features:**
- Restaurant directory component
- Full restaurant catalog

**When to Edit:**
- Change layout of restaurant page
- Add filters or sorting

### 5. **app/restaurants/[id]/page.tsx**
Individual restaurant detail page.

**Features:**
- Dynamic routing by restaurant ID
- Restaurant detail component
- Reviews section

**When to Edit:**
- Change restaurant detail layout
- Add menu or booking feature

### 6. **app/resources/page.tsx**
Resources directory page.

**Features:**
- Educational resources list
- Filter by category

**When to Edit:**
- Modify resources layout
- Add new resource types

### 7. **app/submit-review/page.tsx**
Review submission page.

**Features:**
- Protected route (auth required)
- Review form
- Redirects to restaurants after submit

**When to Edit:**
- Change form fields
- Modify success behavior

### 8. **app/about/page.tsx**
About page with company information.

**Contains:**
- Mission statement
- Team information
- Company history
- Contact info

**When to Edit:**
- Update company info
- Add team members

### 9. **app/contact/page.tsx**
Contact form page.

**Features:**
- Contact form
- Form validation
- Success messaging

**When to Edit:**
- Change form fields
- Modify form handling

### 10. **app/profile/page.tsx**
User profile page.

**Features:**
- Protected route (auth required)
- User profile display
- Profile editing

**When to Edit:**
- Add profile fields
- Change profile layout

### 11. **app/auth/signin/page.tsx**
Sign in page.

**Features:**
- Sign in form
- Link to sign up
- Link to forgot password

**When to Edit:**
- Change form layout
- Add social login

### 12. **app/auth/signup/page.tsx**
Sign up registration page.

**Features:**
- Registration form
- Password requirements
- Campus selection

**When to Edit:**
- Add profile fields
- Change validation rules

### 13. **app/auth/forgot-password/page.tsx**
Password reset page.

**Features:**
- Password reset form
- Email verification

**When to Edit:**
- Change reset flow
- Modify email template

### 14. **app/privacy/page.tsx**
Privacy policy page.

**Contains:**
- Legal privacy information
- Data collection practices

**When to Edit:**
- Update privacy policy
- Change legal terms

### 15. **app/terms/page.tsx**
Terms of service page.

**Contains:**
- Legal terms
- Service conditions
- Liability information

**When to Edit:**
- Update terms
- Add new policies

### 16. **app/not-found.tsx**
404 error page.

**Features:**
- 404 message
- Link back to home

**When to Edit:**
- Change error message
- Add suggestions

---

## 🧩 Layout Components (components/layout/)

### 17. **components/layout/site-layout.tsx**
Main layout wrapper for all pages.

**Props:**
```typescript
{ children: React.ReactNode }
```

**Contains:**
- Navbar component
- Footer component
- Children render

**Usage:**
```typescript
<SiteLayout>
  <YourPageContent />
</SiteLayout>
```

### 18. **components/layout/navbar.tsx**
Navigation bar component.

**Features:**
- Logo/home link
- Navigation links
- Mobile hamburger menu
- Auth buttons
- Responsive design

**Navigation Links:**
- Home
- Restaurants
- Resources
- About
- Contact

**Auth State:**
- Shows Sign In / Sign Up when not authenticated
- Shows Profile / Sign Out when authenticated

**When to Edit:**
- Add/remove nav links
- Change mobile menu behavior
- Modify auth buttons

### 19. **components/layout/footer.tsx**
Footer component.

**Sections:**
- Quick Links
- Resources Links
- Legal Links (Privacy, Terms)
- Social Links
- Copyright

**When to Edit:**
- Add social media links
- Change footer sections
- Update company info

---

## 🎴 Card Components (components/cards/)

### 20. **components/cards/restaurant-card.tsx**
Reusable restaurant card component.

**Props:**
```typescript
{
  id: string;
  name: string;
  cuisine: string;
  campus: string;
  rating: number;
  reviews: number;
  image: string;
  isFavorite?: boolean;
  onFavoriteToggle?: (id: string) => void;
}
```

**Features:**
- Restaurant image
- Name and cuisine
- Rating display
- Review count
- Favorite button
- Link to detail page

**When to Edit:**
- Change card layout
- Add new fields
- Modify styling

### 21. **components/cards/resource-card.tsx**
Reusable resource card component.

**Props:**
```typescript
{
  id: string;
  title: string;
  description: string;
  category: string;
  link: string;
}
```

**Features:**
- Resource title
- Description
- Category badge
- External link button
- Icon based on category

**When to Edit:**
- Change card layout
- Add new fields
- Modify link behavior

---

## 🏠 Home Section Components (components/home/)

### 22. **components/home/hero.tsx**
Hero banner section on home page.

**Features:**
- Large headline
- Subtitle
- CTA button
- Background image
- Responsive design

**When to Edit:**
- Change hero text
- Modify CTA button
- Change background

### 23. **components/home/featured-restaurants.tsx**
Featured restaurants section on home page.

**Features:**
- Section title
- Grid of restaurant cards
- Links to full directory
- Responsive grid layout

**When to Edit:**
- Change featured restaurants
- Modify grid layout
- Add section filters

### 24. **components/home/testimonials.tsx**
User testimonials section on home page.

**Features:**
- Testimonial cards
- User avatars
- Ratings
- Quote text
- Carousel or grid layout

**When to Edit:**
- Add/remove testimonials
- Change layout
- Modify testimonial data

### 25. **components/home/cta.tsx**
Call-to-action section on home page.

**Features:**
- CTA headline
- CTA button
- Background color
- Responsive design

**When to Edit:**
- Change CTA text
- Modify button action
- Change styling

---

## 🍽️ Restaurant Components (components/restaurants/)

### 26. **components/restaurants/restaurant-directory.tsx**
Restaurant list with search and filters.

**Features:**
- Search by name
- Filter by cuisine
- Filter by campus
- Sort options
- Responsive grid
- Pagination (if many)

**State:**
- Search query
- Selected filters
- Sort option
- Current page

**When to Edit:**
- Add/remove filters
- Change search behavior
- Modify sorting
- Update grid layout

### 27. **components/restaurants/restaurant-detail.tsx**
Detailed restaurant view.

**Features:**
- Large restaurant image
- Restaurant info (address, hours, phone)
- Menu information
- Review section
- Rating display
- Favorite button
- Contact buttons

**When to Edit:**
- Add menu section
- Change review layout
- Add booking feature
- Modify contact buttons

---

## 📚 Resource Components (components/resources/)

### 28. **components/resources/resource-directory.tsx**
Resource list with filtering.

**Features:**
- Resource cards grid
- Filter by category
- Search functionality
- Responsive layout

**Categories:**
- Nutrition
- Wellness
- Budget
- Allergens
- Meal Plans

**When to Edit:**
- Add resource categories
- Change filter behavior
- Modify grid layout
- Add sorting

---

## 👤 Profile Components (components/profile/)

### 29. **components/profile/profile-content.tsx**
User profile display and edit.

**Features:**
- Profile information display
- Edit mode toggle
- Avatar display
- Edit form with validation
- Save/cancel buttons

**Editable Fields:**
- Full Name
- Campus
- Dietary Restrictions
- Bio/About

**When to Edit:**
- Add profile fields
- Change edit form
- Modify validation
- Update styling

---

## 🔐 Auth Components (components/auth/)

### 30. **components/auth/signin-form.tsx**
Sign in form component.

**Fields:**
- Email input
- Password input
- Remember me checkbox
- Sign in button
- Sign up link

**Validation:**
- Email format
- Password required

**When to Edit:**
- Add fields
- Change validation
- Add social login
- Modify styling

### 31. **components/auth/signup-form.tsx**
Sign up registration form.

**Fields:**
- Email input
- Password input
- Confirm password
- Full name input
- Campus dropdown
- Dietary restrictions (optional)
- Terms checkbox

**Validation:**
- Email format & uniqueness
- Password strength
- Passwords match
- Name required
- Campus required

**When to Edit:**
- Add profile fields
- Change validation
- Modify form layout

### 32. **components/auth/forgot-password-form.tsx**
Password reset form.

**Fields:**
- Email input
- Reset button

**Flow:**
1. User enters email
2. Form validates
3. Show success message
4. Link to sign in

**When to Edit:**
- Change email handling
- Modify success message
- Add verification step

### 33. **components/auth/protected-route.tsx**
Auth guard component for protected pages.

**Behavior:**
- Checks if user is authenticated
- Shows content if authenticated
- Redirects to sign in if not authenticated
- Shows loading state while checking

**Usage:**
```typescript
<ProtectedRoute>
  <YourProtectedContent />
</ProtectedRoute>
```

**When to Edit:**
- Change redirect behavior
- Modify loading state
- Change redirect URL

---

## 📝 Form Components (components/forms/)

### 34. **components/forms/contact-form.tsx**
General contact form.

**Fields:**
- Name (text)
- Email (email)
- Subject (text)
- Message (textarea)
- Newsletter opt-in (checkbox)

**Validation:**
- All fields required
- Valid email format
- Min 10 chars message

**On Submit:**
- Validates form
- Shows success message
- Clears form

**When to Edit:**
- Add fields
- Change validation
- Modify success handling

### 35. **components/forms/submit-review-form.tsx**
Restaurant review submission form.

**Fields:**
- Restaurant (select dropdown)
- Rating (1-5 stars)
- Review title (text)
- Review content (textarea)
- Would recommend (checkbox)

**Validation:**
- Restaurant required
- Rating required (1-5)
- Title min 5 chars
- Content min 20 chars

**On Submit:**
- Validates form
- Stores review
- Shows success
- Redirects to restaurant page

**Auth Required:** Yes - only authenticated users can submit

**When to Edit:**
- Add review fields
- Change rating system
- Modify submission handling

---

## 🎨 UI Components (components/ui/)

These are shadcn/ui pre-built components. Located in `components/ui/`:

- **button.tsx** - Reusable button with variants
- **input.tsx** - Text input field
- **card.tsx** - Card container
- **alert.tsx** - Alert message box
- **avatar.tsx** - User avatar
- **badge.tsx** - Tag/badge component
- **dialog.tsx** - Modal dialog
- **dropdown-menu.tsx** - Dropdown menu
- **select.tsx** - Select/dropdown input
- **textarea.tsx** - Multi-line text input
- **tabs.tsx** - Tab navigation
- **accordion.tsx** - Collapsible sections

**Import Example:**
```typescript
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Card } from '@/components/ui/card';
```

---

## 🎯 Context & State (contexts/)

### 36. **contexts/auth-context.tsx**
Authentication context for app-wide auth state.

**Provides:**
```typescript
{
  user: User | null;
  isLoading: boolean;
  signUp(email, password, fullName, campus): Promise<void>;
  signIn(email, password): Promise<void>;
  signOut(): void;
  updateProfile(updates): void;
  resetPassword(email): Promise<void>;
}
```

**Storage:**
- User data: localStorage['campusbite_user']
- Session: localStorage['campusbite_session']

**Usage in Components:**
```typescript
const { user, signIn, signOut } = useAuth();
```

**When to Edit:**
- Add auth methods
- Change user data structure
- Modify validation

---

## 💾 Data Files (data/)

### 37. **data/sample-data.ts**
Sample restaurant and resource data.

**Exports:**
```typescript
restaurants: Restaurant[]
resources: Resource[]
testimonials: Testimonial[]
reviews: Review[]
```

**When to Edit:**
- Add new restaurants
- Add new resources
- Update sample data
- Modify testimonials

**Data Structure Examples:**

**Restaurant:**
```typescript
{
  id: "1",
  name: "Pizza Palace",
  cuisine: "Italian",
  campus: "North Campus",
  address: "123 Main St",
  phone: "555-0100",
  website: "pizzapalace.com",
  hours: { /* day: hours */ },
  priceRange: "$$",
  rating: 4.5,
  reviews: 128,
  image: "/images/restaurant-1.jpg",
  specialties: ["Pizza", "Pasta"],
  delivery: true,
  takeout: true,
  diningIn: true,
}
```

**Resource:**
```typescript
{
  id: "1",
  title: "Nutrition Guide",
  description: "Learn about balanced nutrition",
  category: "Nutrition",
  content: "Full text content...",
  link: "https://example.com",
  createdAt: new Date(),
}
```

---

## ⚙️ Configuration Files

### 38. **package.json**
Project dependencies and scripts.

**Key Scripts:**
```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "next lint"
}
```

**Main Dependencies:**
- next: React framework
- react: UI library
- tailwindcss: Styling
- zod: Validation
- lucide-react: Icons

### 39. **tsconfig.json**
TypeScript configuration.

**Key Settings:**
- Strict type checking enabled
- Path aliases (@/ for src)
- Next.js integration

### 40. **next.config.ts**
Next.js configuration.

**Includes:**
- Image optimization
- API routes
- Middleware setup

### 41. **tailwind.config.ts**
Tailwind CSS configuration.

**Contains:**
- Color palette
- Custom plugins
- Theme extensions

### 42. **components.json**
shadcn/ui configuration.

**Defines:**
- UI components location
- Import aliases
- Component settings

---

## 📄 Documentation Files

### 43. **SETUP_GUIDE.md**
Complete setup and deployment guide (this file).

### 44. **TECHNICAL_REFERENCE.md**
Technical API and code reference.

### 45. **README.md**
Project overview and quick start.

---

## 📊 Summary Stats

**Total Files:** 45+

**Breakdown:**
- Pages: 16
- Layout: 3
- Cards: 2
- Home Sections: 4
- Restaurant: 2
- Resources: 1
- Profile: 1
- Auth: 4
- Forms: 2
- UI Components: 15+
- Contexts: 1
- Data: 1
- Config: 4
- Docs: 3

**Code Organization:**
- Pages under 50 lines each
- Components under 300 lines
- All modular and reusable

---

## 🚀 Quick Navigation

**To Edit:**
1. Design → `app/globals.css`
2. Navigation → `components/layout/navbar.tsx`
3. Pages → `app/*.tsx`
4. Forms → `components/forms/*.tsx`
5. Data → `data/sample-data.ts`

**To Add:**
1. New page → Create `app/new-page/page.tsx`
2. New component → Create in `components/`
3. New form → Create in `components/forms/`
4. New data → Update `data/sample-data.ts`

---

This index covers every file in the CampusBite project. Use this as a reference for understanding the codebase structure!
