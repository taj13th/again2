# CampusBite - Technical Reference & Code Documentation

## Table of Contents
1. [Authentication Context](#authentication-context)
2. [Component Props & APIs](#component-props--apis)
3. [Data Types](#data-types)
4. [Utility Functions](#utility-functions)
5. [API Routes](#api-routes)
6. [Environment Variables](#environment-variables)
7. [Code Examples](#code-examples)

---

## Authentication Context

**File:** `contexts/auth-context.tsx`

### Context Shape

```typescript
interface User {
  id: string;
  email: string;
  fullName: string;
  campus: string;
  dietaryRestrictions?: string[];
  favoriteRestaurants?: string[];
  createdAt: Date;
}

interface AuthContextType {
  user: User | null;
  isLoading: boolean;
  signUp: (email: string, password: string, fullName: string, campus: string) => Promise<void>;
  signIn: (email: string, password: string) => Promise<void>;
  signOut: () => void;
  updateProfile: (updates: Partial<User>) => void;
  resetPassword: (email: string) => Promise<void>;
}
```

### Usage in Components

```typescript
import { useAuth } from '@/contexts/auth-context';

export default function MyComponent() {
  const { user, signIn, signOut, isLoading } = useAuth();

  return (
    <div>
      {user ? (
        <div>
          <p>Welcome, {user.fullName}</p>
          <button onClick={signOut}>Sign Out</button>
        </div>
      ) : (
        <button onClick={() => signIn('email', 'password')}>Sign In</button>
      )}
    </div>
  );
}
```

---

## Component Props & APIs

### Layout Components

#### `SiteLayout`
Wraps pages with Navbar and Footer.

```typescript
interface SiteLayoutProps {
  children: React.ReactNode;
}

<SiteLayout>
  <YourPageContent />
</SiteLayout>
```

#### `Navbar`
Navigation bar with mobile menu.

```typescript
// Props
interface NavbarProps {
  // Auto-handled - no manual props needed
}

// Features:
// - Mobile hamburger menu
// - Logo click navigates home
// - Auth buttons (Sign In / Profile + Sign Out)
// - Links: Home, Restaurants, Resources, About, Contact
```

#### `Footer`
Footer with links and copyright.

```typescript
// Footer sections:
// - Quick Links
// - Resources
// - Legal (Privacy, Terms)
// - Copyright & Social Links
```

### Card Components

#### `RestaurantCard`
Displays restaurant preview.

```typescript
interface RestaurantCardProps {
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

<RestaurantCard
  id="1"
  name="Pizza Palace"
  cuisine="Italian"
  campus="North Campus"
  rating={4.5}
  reviews={128}
  image="/images/restaurant-1.jpg"
/>
```

#### `ResourceCard`
Displays resource information.

```typescript
interface ResourceCardProps {
  id: string;
  title: string;
  description: string;
  category: string;
  link: string;
}

<ResourceCard
  id="1"
  title="Nutrition Guide"
  description="Learn about balanced nutrition for students"
  category="Wellness"
  link="https://example.com"
/>
```

### Form Components

#### `SignUpForm`
User registration form.

```typescript
// Validation Rules:
// - Email: valid format, unique
// - Password: min 8 chars, 1 uppercase, 1 number, 1 special char
// - Full Name: required, 2+ chars
// - Campus: required from dropdown

// Usage:
<SignUpForm />

// On success: redirects to home with user logged in
```

#### `SignInForm`
User login form.

```typescript
// Fields:
// - Email: valid format
// - Password: required

// Usage:
<SignInForm />

// On success: stores session, redirects to home
// On error: displays error message
```

#### `ContactForm`
Contact form for inquiries.

```typescript
// Fields:
// - Name (text)
// - Email (email)
// - Subject (text)
// - Message (textarea)
// - Newsletter opt-in (checkbox)

// On submit: validates, shows success message, clears form
<ContactForm />
```

#### `SubmitReviewForm`
Restaurant review submission.

```typescript
// Fields:
// - Restaurant (select - auto-populated from URL)
// - Rating (1-5 stars)
// - Title (text)
// - Review (textarea)
// - Would Recommend (checkbox)

// Auth Required: Yes (uses ProtectedRoute)
<SubmitReviewForm />
```

---

## Data Types

### Restaurant

```typescript
interface Restaurant {
  id: string;
  name: string;
  cuisine: string;
  campus: "North Campus" | "South Campus" | "Downtown";
  address: string;
  phone: string;
  website: string;
  hours: {
    monday: string;
    tuesday: string;
    wednesday: string;
    thursday: string;
    friday: string;
    saturday: string;
    sunday: string;
  };
  priceRange: "$" | "$$" | "$$$" | "$$$$";
  rating: number; // 0-5
  reviews: number;
  image: string;
  specialties: string[];
  delivery: boolean;
  takeout: boolean;
  diningIn: boolean;
}
```

### Review

```typescript
interface Review {
  id: string;
  restaurantId: string;
  userId: string;
  userName: string;
  rating: number; // 1-5
  title: string;
  content: string;
  wouldRecommend: boolean;
  createdAt: Date;
  helpful: number;
}
```

### Resource

```typescript
interface Resource {
  id: string;
  title: string;
  description: string;
  category: "Nutrition" | "Wellness" | "Budget" | "Allergens" | "Meal Plans";
  content: string;
  link: string;
  createdAt: Date;
}
```

---

## Utility Functions

### Form Validation

All forms use **Zod** for validation:

```typescript
import { z } from 'zod';

// Example: Email validation
const emailSchema = z.string().email("Invalid email");

// Example: Password validation
const passwordSchema = z.string()
  .min(8, "Min 8 characters")
  .regex(/[A-Z]/, "1 uppercase letter")
  .regex(/\d/, "1 number")
  .regex(/[!@#$%]/, "1 special character");

// Example: Form schema
const signUpSchema = z.object({
  email: emailSchema,
  password: passwordSchema,
  fullName: z.string().min(2),
  campus: z.enum(["North", "South", "Downtown"]),
});

// Validate data
const result = signUpSchema.safeParse(formData);
if (!result.success) {
  // Handle errors
  console.log(result.error.flatten());
}
```

### XSS Sanitization

```typescript
// Used in forms to prevent XSS attacks
function sanitizeInput(input: string): string {
  return input
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#x27;");
}

// Applied automatically in form submissions
```

### Safe Link Handler

```typescript
// All external links use:
<a 
  href="https://example.com" 
  rel="noopener noreferrer" 
  target="_blank"
>
  Link Text
</a>
```

---

## API Routes

Currently, the app uses mock data stored in localStorage. When ready to add backend:

### Proposed API Endpoints

```
Authentication:
POST   /api/auth/signup        - Register user
POST   /api/auth/signin        - Login user
POST   /api/auth/signout       - Logout user
POST   /api/auth/forgot-password - Reset password
GET    /api/auth/me            - Get current user

Restaurants:
GET    /api/restaurants        - Get all restaurants
GET    /api/restaurants/:id    - Get restaurant details
GET    /api/restaurants/:id/reviews - Get reviews
POST   /api/restaurants/:id/reviews - Submit review

Resources:
GET    /api/resources          - Get all resources
GET    /api/resources?category=nutrition - Filter by category

User Profile:
GET    /api/profile            - Get user profile
PUT    /api/profile            - Update profile
GET    /api/profile/favorites  - Get favorite restaurants
POST   /api/profile/favorites  - Add to favorites

Contact:
POST   /api/contact            - Submit contact form
```

---

## Environment Variables

### Current (.env.local)

```env
# No backend env vars needed for mock auth
# When connecting to Supabase, add:
NEXT_PUBLIC_SUPABASE_URL=your_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
```

### Build-time Variables

```env
NEXT_PUBLIC_APP_NAME=CampusBite
NEXT_PUBLIC_APP_DESCRIPTION=Discover the best dining spots on campus
```

---

## Code Examples

### Example 1: Creating a Protected Page

```typescript
// app/my-dashboard/page.tsx
import { ProtectedRoute } from '@/components/auth/protected-route';
import SiteLayout from '@/components/layout/site-layout';

export default function Dashboard() {
  return (
    <SiteLayout>
      <ProtectedRoute>
        <div className="max-w-4xl mx-auto py-8">
          <h1 className="text-4xl font-bold mb-6">Dashboard</h1>
          {/* Protected content */}
        </div>
      </ProtectedRoute>
    </SiteLayout>
  );
}
```

### Example 2: Using Auth Context

```typescript
// components/my-component.tsx
'use client';

import { useAuth } from '@/contexts/auth-context';

export default function MyComponent() {
  const { user, signOut, isLoading } = useAuth();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {user ? (
        <>
          <p>Hello, {user.fullName}!</p>
          <p>Campus: {user.campus}</p>
          <button 
            onClick={signOut}
            className="bg-red-500 text-white px-4 py-2 rounded"
          >
            Sign Out
          </button>
        </>
      ) : (
        <p>Not logged in</p>
      )}
    </div>
  );
}
```

### Example 3: Adding a New Page

```typescript
// app/new-feature/page.tsx
import SiteLayout from '@/components/layout/site-layout';

export const metadata = {
  title: 'New Feature | CampusBite',
  description: 'Discover this amazing feature',
};

export default function NewFeaturePage() {
  return (
    <SiteLayout>
      <div className="max-w-4xl mx-auto py-12">
        <h1 className="text-4xl font-bold mb-4">New Feature</h1>
        <p className="text-gray-600">Feature description here...</p>
      </div>
    </SiteLayout>
  );
}
```

### Example 4: Creating a Form Component

```typescript
// components/forms/my-form.tsx
'use client';

import { useState } from 'react';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export default function MyForm() {
  const [data, setData] = useState({ name: '', email: '' });
  const [error, setError] = useState('');
  const [success, setSuccess] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    const result = schema.safeParse(data);
    if (!result.success) {
      setError(result.error.message);
      return;
    }

    // Handle form submission
    setSuccess(true);
    setData({ name: '', email: '' });
  };

  return (
    <form onSubmit={handleSubmit} className="max-w-md mx-auto">
      <Input
        placeholder="Name"
        value={data.name}
        onChange={(e) => setData({ ...data, name: e.target.value })}
      />
      <Input
        type="email"
        placeholder="Email"
        value={data.email}
        onChange={(e) => setData({ ...data, email: e.target.value })}
      />
      {error && <p className="text-red-500">{error}</p>}
      {success && <p className="text-green-500">Success!</p>}
      <Button type="submit">Submit</Button>
    </form>
  );
}
```

### Example 5: Using Sample Data

```typescript
// components/my-component.tsx
'use client';

import { restaurants } from '@/data/sample-data';
import { RestaurantCard } from '@/components/cards/restaurant-card';

export default function RestaurantList() {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {restaurants.map((restaurant) => (
        <RestaurantCard
          key={restaurant.id}
          {...restaurant}
        />
      ))}
    </div>
  );
}
```

---

## Styling Guide

### Color Variables

```css
/* Primary Brand Colors */
--primary: #F96167         /* Coral */
--secondary: #2F3C7E       /* Navy */
--accent: #F9E795          /* Cream */

/* Neutral Colors */
--background: #FFFFFF      /* White */
--foreground: #000000      /* Black */
--muted: #F5F5F5          /* Light Gray */
--muted-foreground: #666666 /* Dark Gray */
```

### Utility Classes

```typescript
// Flexbox
<div className="flex items-center justify-between gap-4">

// Grid
<div className="grid grid-cols-3 gap-4 md:grid-cols-2 lg:grid-cols-4">

// Spacing
<div className="p-4 m-2 my-6">

// Text
<h1 className="text-4xl font-bold text-center">
<p className="text-gray-600 leading-relaxed">

// Responsive
<div className="w-full md:w-1/2 lg:w-1/3">
```

---

## Debugging Tips

### Enable Debug Logs

Add to any component:

```typescript
console.log("[v0] Debug message:", data);
```

### Check Browser Console

1. Press F12 to open DevTools
2. Go to Console tab
3. Look for [v0] prefixed messages

### Inspect Auth State

```typescript
// In browser console:
JSON.parse(localStorage.getItem('campusbite_user'))
JSON.parse(localStorage.getItem('campusbite_session'))
```

### Check Component Props

```typescript
export default function MyComponent(props: any) {
  console.log("[v0] Component props:", props);
  return <div>Component</div>;
}
```

---

## Performance Optimization

### Image Optimization

```typescript
// Use Next.js Image component
import Image from 'next/image';

<Image
  src="/images/restaurant.jpg"
  alt="Restaurant"
  width={400}
  height={300}
  loading="lazy"
/>
```

### Component Code Splitting

```typescript
// Dynamic imports for heavy components
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('@/components/heavy'));
```

### Memoization

```typescript
import { memo } from 'react';

const MemoizedCard = memo(function Card({ item }) {
  return <div>{item.name}</div>;
});
```

---

This document should cover most development scenarios. For more help, check the official docs!
