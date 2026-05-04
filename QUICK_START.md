# CampusBite - Quick Start Examples

Quick copy-paste code snippets for common tasks.

---

## 🚀 Getting Started

### Start Development Server
```bash
cd campusbite
npm install
npm run dev
# Open http://localhost:3000
```

### Build for Production
```bash
npm run build
npm start
```

---

## 🎨 Design & Styling

### Add Custom Color
Edit `app/globals.css`:
```css
:root {
  --primary: 0 78% 63%;      /* Your color */
}
```

### Create Styled Button
```typescript
import { Button } from '@/components/ui/button';

<Button variant="default">Click me</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="outline">Outline</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="hero" size="lg">Hero Button</Button>
```

### Create Responsive Grid
```typescript
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {items.map(item => (
    <div key={item.id}>{item.name}</div>
  ))}
</div>
```

---

## 📄 Pages & Routing

### Create New Page
```bash
# 1. Create file
mkdir app/my-new-page
touch app/my-new-page/page.tsx
```

```typescript
// 2. Add content to app/my-new-page/page.tsx
import SiteLayout from '@/components/layout/site-layout';

export const metadata = {
  title: 'My Page | CampusBite',
  description: 'Page description here',
};

export default function MyPage() {
  return (
    <SiteLayout>
      <div className="max-w-4xl mx-auto py-12">
        <h1 className="text-4xl font-bold mb-4">My Page</h1>
        <p className="text-gray-600">Content here...</p>
      </div>
    </SiteLayout>
  );
}
```

### Link Between Pages
```typescript
import Link from 'next/link';

<Link href="/restaurants">
  View Restaurants
</Link>
```

### Dynamic Route (Restaurant Detail)
```bash
# Already exists: app/restaurants/[id]/page.tsx
# Access ID via: useParams() hook or props
```

---

## 🔐 Authentication

### Check if User Logged In
```typescript
'use client';

import { useAuth } from '@/contexts/auth-context';

export default function MyComponent() {
  const { user, isLoading } = useAuth();

  if (isLoading) return <p>Loading...</p>;
  if (!user) return <p>Not logged in</p>;

  return <p>Hello, {user.fullName}!</p>;
}
```

### Protect a Page
```typescript
import { ProtectedRoute } from '@/components/auth/protected-route';

export default function ProtectedPage() {
  return (
    <ProtectedRoute>
      <div>Only logged in users see this</div>
    </ProtectedRoute>
  );
}
```

### Sign Out User
```typescript
const { signOut } = useAuth();

<button onClick={signOut}>Sign Out</button>
```

### Access User Profile
```typescript
const { user, updateProfile } = useAuth();

// Get profile data
console.log(user.fullName, user.campus);

// Update profile
updateProfile({
  fullName: 'New Name',
  campus: 'North Campus',
});
```

---

## 📝 Forms

### Create New Form
```typescript
// 1. Create in components/forms/my-form.tsx
'use client';

import { useState } from 'react';
import { z } from 'zod';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Alert } from '@/components/ui/alert';

const schema = z.object({
  name: z.string().min(2, 'Min 2 characters'),
  email: z.string().email('Invalid email'),
});

export default function MyForm() {
  const [data, setData] = useState({ name: '', email: '' });
  const [error, setError] = useState('');
  const [success, setSuccess] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    
    const result = schema.safeParse(data);
    if (!result.success) {
      setError(result.error.errors[0].message);
      return;
    }

    // Handle success
    setSuccess(true);
    setData({ name: '', email: '' });
    setTimeout(() => setSuccess(false), 3000);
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
      
      {error && <Alert>{error}</Alert>}
      {success && <Alert className="bg-green-50">Submitted!</Alert>}
      
      <Button type="submit">Submit</Button>
    </form>
  );
}
```

### Add Form to Page
```typescript
// In app/my-form-page/page.tsx
import MyForm from '@/components/forms/my-form';

export default function FormPage() {
  return (
    <SiteLayout>
      <div className="max-w-2xl mx-auto py-12">
        <h1 className="text-3xl font-bold mb-6">My Form</h1>
        <MyForm />
      </div>
    </SiteLayout>
  );
}
```

### Add Validation
```typescript
import { z } from 'zod';

// Email validation
const email = z.string().email('Invalid email');

// Password validation
const password = z.string()
  .min(8, 'Min 8 characters')
  .regex(/[A-Z]/, 'Need uppercase')
  .regex(/[0-9]/, 'Need number')
  .regex(/[!@#$]/, 'Need special char');

// Custom validation
const username = z.string()
  .min(3)
  .max(20)
  .regex(/^[a-zA-Z0-9_]+$/, 'Only alphanumeric and underscore');

// Array validation
const tags = z.array(z.string()).min(1).max(5);

// Conditional validation
const address = z.object({
  country: z.string(),
  state: z.string(),
}).refine((data) => {
  if (data.country === 'USA') return !!data.state;
  return true;
}, 'State required for USA');
```

---

## 🎴 Components

### Display Restaurant Card
```typescript
import { RestaurantCard } from '@/components/cards/restaurant-card';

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

### Display Resource Card
```typescript
import { ResourceCard } from '@/components/cards/resource-card';

<ResourceCard
  id="1"
  title="Nutrition Guide"
  description="Learn nutrition tips"
  category="Nutrition"
  link="https://example.com"
/>
```

### Create Custom Card
```typescript
// components/cards/my-card.tsx
import { Card } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';

interface MyCardProps {
  title: string;
  description: string;
  badge: string;
}

export function MyCard({ title, description, badge }: MyCardProps) {
  return (
    <Card className="p-4 hover:shadow-lg transition-shadow">
      <div className="flex justify-between items-start mb-2">
        <h3 className="font-semibold">{title}</h3>
        <Badge>{badge}</Badge>
      </div>
      <p className="text-gray-600 text-sm">{description}</p>
    </Card>
  );
}
```

---

## 📊 Data & Lists

### Display List with Data
```typescript
import { restaurants } from '@/data/sample-data';

export default function RestaurantList() {
  return (
    <div className="space-y-4">
      {restaurants.map((restaurant) => (
        <div key={restaurant.id} className="p-4 border rounded">
          <h3 className="font-bold">{restaurant.name}</h3>
          <p className="text-gray-600">{restaurant.cuisine}</p>
        </div>
      ))}
    </div>
  );
}
```

### Filter Data
```typescript
const italianRestaurants = restaurants.filter(
  r => r.cuisine === 'Italian'
);

const northCampusRestaurants = restaurants.filter(
  r => r.campus === 'North Campus'
);

const topRated = restaurants.sort((a, b) => b.rating - a.rating);
```

### Add New Item to Data
Edit `data/sample-data.ts`:
```typescript
export const restaurants = [
  // ... existing restaurants
  {
    id: "7",
    name: "New Restaurant",
    cuisine: "Cuisine Type",
    campus: "North Campus",
    address: "123 Street",
    phone: "555-0100",
    website: "example.com",
    hours: {
      monday: "10am-10pm",
      tuesday: "10am-10pm",
      wednesday: "10am-10pm",
      thursday: "10am-10pm",
      friday: "10am-11pm",
      saturday: "10am-11pm",
      sunday: "11am-10pm",
    },
    priceRange: "$$",
    rating: 4.5,
    reviews: 0,
    image: "/images/restaurant-1.jpg",
    specialties: ["Pizza", "Pasta"],
    delivery: true,
    takeout: true,
    diningIn: true,
  },
];
```

---

## 🎯 Common Tasks

### Add Custom Hook
```typescript
// hooks/useWindowSize.ts
import { useState, useEffect } from 'react';

export function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    function handleResize() {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    }

    window.addEventListener('resize', handleResize);
    handleResize();
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return size;
}

// Usage:
const size = useWindowSize();
```

### Add Utility Function
```typescript
// lib/utils.ts
export function formatPrice(price: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
  }).format(price);
}

export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat('en-US').format(date);
}

export function truncate(text: string, length: number): string {
  return text.length > length ? text.slice(0, length) + '...' : text;
}

// Usage:
formatPrice(19.99)    // "$19.99"
formatDate(new Date()) // "5/2/2026"
truncate("Long text", 5) // "Long ..."
```

### Add Local Storage Handler
```typescript
// lib/storage.ts
export function useLocalStorage(key: string, initialValue: any) {
  const [storedValue, setStoredValue] = React.useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = (value: any) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error(error);
    }
  };

  return [storedValue, setValue];
}

// Usage:
const [favorites, setFavorites] = useLocalStorage('favorites', []);
```

### Add Toast Notification
```typescript
// Create a simple toast
const showToast = (message: string, type: 'success' | 'error' = 'success') => {
  const toast = document.createElement('div');
  toast.className = `fixed bottom-4 right-4 p-4 rounded ${
    type === 'success' ? 'bg-green-500' : 'bg-red-500'
  } text-white`;
  toast.textContent = message;
  document.body.appendChild(toast);
  
  setTimeout(() => toast.remove(), 3000);
};

// Usage:
showToast('Restaurant added to favorites!', 'success');
showToast('Error occurred', 'error');
```

---

## 🔧 Debugging

### Console Log with v0 Prefix
```typescript
console.log("[v0] Debug message:", data);
console.log("[v0] User object:", user);
console.log("[v0] Form data:", formData);
```

### Check Auth State
```typescript
// In browser console:
JSON.parse(localStorage.getItem('campusbite_user'))
JSON.parse(localStorage.getItem('campusbite_session'))
```

### Inspect Component Props
```typescript
export default function MyComponent(props: any) {
  console.log("[v0] Component props:", props);
  return <div>Component</div>;
}
```

### Check Form Validation
```typescript
import { z } from 'zod';

const schema = z.object({ name: z.string() });
const result = schema.safeParse({ name: 'John' });

console.log("[v0] Validation result:", result);
if (!result.success) {
  console.log("[v0] Validation errors:", result.error.flatten());
}
```

---

## 🚀 Deployment

### Deploy to Vercel
```bash
# 1. Create GitHub repo
git init
git add .
git commit -m "Initial commit"
git push origin main

# 2. Go to vercel.com
# 3. Import from GitHub
# 4. Deploy (automatic!)
```

### Deploy to Netlify
```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Deploy
netlify deploy --prod
```

### Environment Variables (for future backend)
Create `.env.local`:
```env
NEXT_PUBLIC_APP_NAME=CampusBite
NEXT_PUBLIC_APP_DESCRIPTION=Discover dining on campus

# When using Supabase:
NEXT_PUBLIC_SUPABASE_URL=your_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
```

---

## 📚 Resources

- **Next.js Docs**: https://nextjs.org/docs
- **React Docs**: https://react.dev
- **Tailwind CSS**: https://tailwindcss.com
- **shadcn/ui**: https://ui.shadcn.com
- **Zod Validation**: https://zod.dev

---

**Need more help?**
1. Check SETUP_GUIDE.md for installation
2. Check TECHNICAL_REFERENCE.md for detailed API docs
3. Check CODE_INDEX.md for file structure
4. Check source files for working examples

Happy coding! 🎉
