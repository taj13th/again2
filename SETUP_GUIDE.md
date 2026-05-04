# CampusBite - Complete Setup & Deployment Guide

## Table of Contents
1. [Download Instructions](#download-instructions)
2. [Local Setup](#local-setup)
3. [Project Structure](#project-structure)
4. [File Reference](#file-reference)
5. [Editing & Development](#editing--development)
6. [Deployment](#deployment)
7. [Features Overview](#features-overview)

---

## Download Instructions

### Option 1: Download from v0
1. Click the **three dots** menu in the top right of v0
2. Select **"Download ZIP"**
3. Extract the ZIP file to your desired location
4. Open the folder in your code editor

### Option 2: Clone from GitHub (If Connected)
```bash
git clone https://github.com/taj13th/v0-campus-demo00last.git
cd v0-campus-demo00last
```

### Option 3: Install via shadcn CLI
```bash
npx create-next-app@latest --typescript --tailwind
cd your-app-name
npx shadcn-ui@latest init
# Follow prompts to set up shadcn/ui
```

---

## Local Setup

### Prerequisites
- Node.js 18+ installed
- npm, yarn, pnpm, or bun package manager
- Code editor (VS Code recommended)

### Installation Steps

1. **Navigate to project directory:**
   ```bash
   cd campusbite
   ```

2. **Check which package manager to use:**
   - `pnpm-lock.yaml` → use `pnpm`
   - `package-lock.json` → use `npm`
   - `yarn.lock` → use `yarn`
   - `bun.lockb` → use `bun`

3. **Install dependencies:**
   ```bash
   # Using npm
   npm install

   # Or using pnpm
   pnpm install

   # Or using yarn
   yarn install

   # Or using bun
   bun install
   ```

4. **Start the development server:**
   ```bash
   # Using npm
   npm run dev

   # Or using pnpm
   pnpm dev

   # Or using yarn
   yarn dev

   # Or using bun
   bun dev
   ```

5. **Open in browser:**
   - Navigate to `http://localhost:3000`
   - The app will auto-reload on file changes

---

## Project Structure

```
campusbite/
├── app/                           # Next.js App Router pages
│   ├── auth/
│   │   ├── signin/page.tsx       # Sign in page
│   │   ├── signup/page.tsx       # Sign up page
│   │   └── forgot-password/page.tsx
│   ├── restaurants/
│   │   ├── page.tsx              # Restaurant directory
│   │   └── [id]/page.tsx         # Restaurant detail
│   ├── resources/page.tsx        # Resources directory
│   ├── submit-review/page.tsx    # Submit review form
│   ├── about/page.tsx            # About page
│   ├── contact/page.tsx          # Contact page
│   ├── profile/page.tsx          # User profile
│   ├── privacy/page.tsx          # Privacy policy
│   ├── terms/page.tsx            # Terms of service
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Home page
│   ├── globals.css               # Global styles
│   └── not-found.tsx             # 404 page
│
├── components/
│   ├── auth/
│   │   ├── signin-form.tsx       # Sign in form with validation
│   │   ├── signup-form.tsx       # Sign up form with validation
│   │   ├── forgot-password-form.tsx
│   │   └── protected-route.tsx   # Auth guard component
│   │
│   ├── forms/
│   │   ├── contact-form.tsx      # Contact form
│   │   └── submit-review-form.tsx # Review submission form
│   │
│   ├── home/
│   │   ├── hero.tsx              # Hero section
│   │   ├── featured-restaurants.tsx
│   │   ├── testimonials.tsx      # User testimonials
│   │   └── cta.tsx               # Call-to-action section
│   │
│   ├── layout/
│   │   ├── navbar.tsx            # Navigation bar with mobile menu
│   │   ├── footer.tsx            # Footer
│   │   └── site-layout.tsx       # Layout wrapper
│   │
│   ├── cards/
│   │   ├── restaurant-card.tsx   # Restaurant card component
│   │   └── resource-card.tsx     # Resource card component
│   │
│   ├── restaurants/
│   │   ├── restaurant-directory.tsx # Search & filter
│   │   └── restaurant-detail.tsx    # Detail view
│   │
│   ├── resources/
│   │   └── resource-directory.tsx # Resources list
│   │
│   ├── profile/
│   │   └── profile-content.tsx   # User profile
│   │
│   ├── ui/                       # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   ├── alert.tsx
│   │   └── ... (more UI components)
│   │
│   └── theme-provider.tsx        # Theme context
│
├── contexts/
│   └── auth-context.tsx          # Authentication context (mock auth)
│
├── data/
│   └── sample-data.ts            # Sample restaurant & resource data
│
├── public/
│   └── images/
│       ├── restaurant-1.jpg to restaurant-6.jpg
│       ├── avatar-1.jpg to avatar-3.jpg
│       └── favicon.ico
│
├── package.json                  # Dependencies
├── tsconfig.json                 # TypeScript config
├── next.config.ts                # Next.js config
├── tailwind.config.ts            # Tailwind CSS config
├── components.json               # shadcn/ui config
└── README.md                     # Project README
```

---

## File Reference

### Key Configuration Files

**package.json** - Lists all dependencies and scripts
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

**next.config.ts** - Next.js configuration
```typescript
const nextConfig = {
  // Image optimization
  // API routes
  // Middleware, etc.
};
```

**tailwind.config.ts** - Design tokens and theme
```typescript
// Colors: Coral (#F96167), Navy (#2F3C7E), Cream (#F9E795)
// Typography: Fraunces (headings), Plus Jakarta Sans (body)
```

---

## Editing & Development

### How to Edit Files

#### 1. **Edit Page Content**
Example: Edit home page
```bash
# Open file in editor
app/page.tsx

# Make changes and save
# Page auto-reloads in browser
```

#### 2. **Edit Colors/Styling**
Colors are defined in `app/globals.css` using CSS variables:
```css
:root {
  --background: 0 0% 100%;
  --primary: 0 78% 63%;          /* Coral */
  --secondary: 240 47% 23%;      /* Navy */
  --accent: 43 100% 77%;         /* Cream */
}
```

#### 3. **Edit Sample Data**
Update restaurant/resource data in `data/sample-data.ts`
```typescript
export const restaurants = [
  {
    id: "1",
    name: "Restaurant Name",
    cuisine: "Cuisine Type",
    rating: 4.5,
    // ... more fields
  }
];
```

#### 4. **Edit Forms**
Form files are in `components/forms/`:
- Validation logic uses Zod (see imports)
- Form state uses React hooks
- Error messages displayed inline

#### 5. **Add New Pages**
```bash
# Create new directory and file
mkdir app/new-page
touch app/new-page/page.tsx

# Add content:
export default function NewPage() {
  return (
    <div>
      <h1>New Page</h1>
    </div>
  );
}
```

#### 6. **Edit Navigation Links**
Edit `components/layout/navbar.tsx`:
```typescript
const navItems = [
  { href: "/", label: "Home" },
  { href: "/restaurants", label: "Restaurants" },
  // Add new links here
];
```

### Development Workflow

1. **Make changes** to any file in the `app/` or `components/` directories
2. **Save the file** (Ctrl+S or Cmd+S)
3. **See changes instantly** in browser (hot reload)
4. **Check console** for any errors (browser DevTools: F12)
5. **Test in mobile** view (DevTools responsive mode: Ctrl+Shift+M)

---

## Authentication System (Mock)

The app uses localStorage for mock authentication. No backend needed.

### How it Works

**Sign Up:**
1. User enters email and password
2. Password hashed (bcrypt simulation)
3. User data stored in localStorage
4. User marked as authenticated

**Sign In:**
1. User enters credentials
2. Verified against localStorage data
3. Session token created
4. User logged in

**Profile:**
1. User profile stored after sign up
2. Can be edited on profile page
3. Changes saved to localStorage

### Authentication Files

- `contexts/auth-context.tsx` - Auth logic & state
- `components/auth/signin-form.tsx` - Login form
- `components/auth/signup-form.tsx` - Registration form
- `components/auth/protected-route.tsx` - Route protection

---

## Deployment

### Option 1: Deploy to Vercel (Recommended)

**Prerequisites:** GitHub account

**Steps:**

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/campusbite.git
   git push -u origin main
   ```

2. **Deploy on Vercel:**
   - Go to https://vercel.com
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"
   - Your site is live! 🚀

3. **Environment Variables** (if needed later):
   - Go to Project Settings → Environment Variables
   - Add any required variables

### Option 2: Deploy to Netlify

1. **Connect GitHub:**
   - Go to https://netlify.com
   - Click "New site from Git"
   - Select GitHub and authorize
   - Choose repository

2. **Configure:**
   - Build command: `npm run build`
   - Publish directory: `.next`
   - Click "Deploy"

### Option 3: Self-Hosted (VPS, Heroku, etc.)

1. **Build:**
   ```bash
   npm run build
   ```

2. **Start:**
   ```bash
   npm start
   ```

3. **Configure reverse proxy** (Nginx, Apache) if needed

---

## Features Overview

### ✅ Implemented Features

**Frontend:**
- Responsive mobile-first design
- Dark mode support (via theme provider)
- Navigation with mobile hamburger menu
- Modular component architecture
- Client-side routing (Next.js App Router)

**Pages:**
- Home (hero, featured restaurants, testimonials, CTA)
- Restaurants directory (search, filter by cuisine & campus)
- Restaurant detail pages (reviews, ratings)
- Resources directory (educational resources, filtered by category)
- User authentication (sign up, sign in, forgot password)
- User profile (edit profile info)
- Contact form (contact submissions)
- Review submission form (restaurant reviews)
- About page (company info)
- Terms & Privacy policy pages

**Security & Quality:**
- XSS protection (input sanitization)
- Safe external links (rel="noopener noreferrer")
- Semantic HTML & accessibility (alt text, ARIA labels)
- Mobile responsive with lazy loading
- Zod validation on all forms
- Mock authentication with localStorage

**Design:**
- Color scheme: Coral (primary), Navy (secondary), Cream (accent)
- Typography: Fraunces & Plus Jakarta Sans
- Tailwind CSS utility-first styling
- Reusable card components
- Consistent spacing & layout

---

## Common Tasks

### Add a New Restaurant
Edit `data/sample-data.ts`:
```typescript
{
  id: "7",
  name: "New Restaurant",
  cuisine: "Italian",
  campus: "North Campus",
  address: "123 Main St",
  // ... add other fields
}
```

### Change Brand Colors
Edit `app/globals.css`:
```css
--primary: 0 78% 63%;        /* Change coral */
--secondary: 240 47% 23%;    /* Change navy */
--accent: 43 100% 77%;       /* Change cream */
```

### Add New Form
1. Create component in `components/forms/new-form.tsx`
2. Use Zod for validation
3. Handle submission with state
4. Create page at `app/new-form/page.tsx`

### Connect to Real Database
When ready to use Supabase:
1. Create `.env.local` with Supabase credentials
2. Create Supabase client in `lib/supabase.ts`
3. Replace mock auth with Supabase Auth
4. Update API calls to use Supabase

---

## Troubleshooting

### Port 3000 Already in Use
```bash
# On Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# On Mac/Linux
lsof -ti:3000 | xargs kill -9
```

### Dependencies Not Installing
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Hot Reload Not Working
- Check console for errors (browser DevTools)
- Restart dev server: stop (Ctrl+C) and run `npm run dev`

### Build Errors
```bash
# Check Next.js build
npm run build

# Check for lint errors
npm run lint
```

---

## Performance Tips

1. **Image Optimization:**
   - Use Next.js Image component
   - Images automatically optimized

2. **Code Splitting:**
   - Pages auto-split by Next.js
   - Dynamic imports for large components

3. **Caching:**
   - Static pages generated at build time
   - Set revalidation for dynamic content

4. **Bundle Size:**
   - Check: `npm run build`
   - Analyze: use `npm install webpack-bundle-analyzer`

---

## Support & Resources

- **Next.js Docs:** https://nextjs.org/docs
- **Tailwind CSS:** https://tailwindcss.com/docs
- **shadcn/ui:** https://ui.shadcn.com
- **React:** https://react.dev

---

**Happy coding! 🎉**
