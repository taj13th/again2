# 🍽️ CampusBite - Campus Dining Discovery Platform

A complete, production-ready Next.js application for discovering and reviewing campus dining options.

## 📚 Documentation

**Start with one of these based on your needs:**

### 🚀 [SETUP_GUIDE.md](./SETUP_GUIDE.md) - **Start Here**
Complete guide to downloading, installing, and deploying the app.
- Download instructions (3 options)
- Local development setup
- Project structure overview
- Development workflow
- Deployment to Vercel/Netlify

### 📖 [CODE_INDEX.md](./CODE_INDEX.md)
Complete file-by-file reference with 45+ source files documented.
- Every file listed with its purpose
- What to edit in each file
- Project organization guide

### 🔧 [TECHNICAL_REFERENCE.md](./TECHNICAL_REFERENCE.md)
Detailed technical API and code documentation.
- Component props & interfaces
- Authentication context
- Data types & structures
- API examples
- Debugging tips

### ⚡ [QUICK_START.md](./QUICK_START.md)
Copy-paste code snippets for common tasks.
- Getting started
- Creating pages
- Adding forms
- Using components
- Styling examples

---

## ✨ Features

### Pages (16 total)
- 🏠 Home with hero, featured restaurants, testimonials
- 🍽️ Restaurants directory with search & filters
- 📖 Resources library (nutrition, wellness, budget)
- 👤 User profiles with edit capability
- 🔐 Authentication (sign up, sign in, password reset)
- ✉️ Contact & review submission forms
- ℹ️ About, Privacy, Terms pages
- 404 error page

### Functionality
- ✅ Mock authentication with localStorage
- ✅ Form validation (Zod)
- ✅ Protected routes
- ✅ Search & filtering
- ✅ Responsive design
- ✅ Dark mode support
- ✅ Accessible (semantic HTML, ARIA)
- ✅ XSS protection

### Design
- **Colors:** Coral (#F96167), Navy (#2F3C7E), Cream (#F9E795)
- **Typography:** Fraunces (headings), Plus Jakarta Sans (body)
- **Framework:** Tailwind CSS + shadcn/ui
- **Mobile-first:** Works perfectly on all devices

---

## 🚀 Quick Start

### 1. Download
Go to https://v0.app → Click three dots → "Download ZIP" → Extract

Or clone from GitHub:
```bash
git clone https://github.com/taj13th/v0-campus-demo00last.git
```

### 2. Install
```bash
cd campusbite
npm install
```

### 3. Run
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### 4. Deploy
Push to GitHub → Connect to Vercel → Deploy (automatic!)

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for detailed instructions.

---

## 📂 Project Structure

```
campusbite/
├── app/                    # Next.js pages
│   ├── auth/              # Authentication pages
│   ├── restaurants/       # Restaurant pages
│   ├── resources/         # Resources page
│   ├── profile/           # User profile
│   ├── contact/           # Contact form
│   └── ...                # Other pages
├── components/            # React components
│   ├── auth/              # Auth components
│   ├── layout/            # Navbar, Footer
│   ├── forms/             # Form components
│   ├── cards/             # Card components
│   └── ui/                # shadcn/ui components
├── contexts/              # React contexts
│   └── auth-context.tsx   # Authentication state
├── data/
│   └── sample-data.ts     # Sample restaurants/resources
├── public/
│   └── images/            # Restaurant & avatar images
├── SETUP_GUIDE.md         # Setup & deployment guide
├── CODE_INDEX.md          # File reference
├── TECHNICAL_REFERENCE.md # API documentation
├── QUICK_START.md         # Code snippets
└── README.md              # This file
```

---

## 🎯 Common Tasks

### Create a New Page
```bash
mkdir app/new-page
touch app/new-page/page.tsx
```

See [QUICK_START.md](./QUICK_START.md) for complete example.

### Edit Sample Data
Edit `data/sample-data.ts` to add/modify restaurants and resources.

### Change Colors
Edit `app/globals.css` CSS variables (Coral, Navy, Cream).

### Add Navigation Link
Edit `components/layout/navbar.tsx` to add new links.

### Deploy to Production
Push to GitHub → Go to https://vercel.com → Import repo → Deploy.

See [SETUP_GUIDE.md](./SETUP_GUIDE.md#deployment) for all deployment options.

---

## 🔐 Authentication

Uses **mock authentication** with localStorage (no backend needed).

### Sign Up
```typescript
// User creates account with email/password
// Password validated for strength
// User data stored in localStorage
// Auto-logged in after signup
```

### Sign In
```typescript
// Existing users log in with email/password
// Session created in localStorage
// Can access profile and protected pages
```

### Protected Pages
- `/profile` - Requires authentication
- `/submit-review` - Requires authentication

---

## 🎨 Styling

All styling uses **Tailwind CSS** with custom design tokens.

### Edit Colors
```css
/* app/globals.css */
:root {
  --primary: 0 78% 63%;      /* Coral */
  --secondary: 240 47% 23%;  /* Navy */
  --accent: 43 100% 77%;     /* Cream */
}
```

### Edit Fonts
```typescript
// app/layout.tsx
import { Fraunces, Plus_Jakarta_Sans } from 'next/font/google';
```

See [QUICK_START.md](./QUICK_START.md#🎨-design--styling) for styling examples.

---

## 📋 Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
```

---

## 🛠️ Tech Stack

- **Framework:** Next.js 15
- **UI:** React 19
- **Styling:** Tailwind CSS v4
- **Components:** shadcn/ui
- **Validation:** Zod
- **Language:** TypeScript
- **Icons:** Lucide React
- **Authentication:** Mock (localStorage)

---

## 📱 Responsive

Fully responsive across all devices:
- Mobile (< 640px)
- Tablet (640px - 1024px)
- Desktop (> 1024px)

Test with DevTools responsive mode: Press F12 → Toggle device toolbar

---

## 🔒 Security

- ✅ XSS prevention (input sanitization)
- ✅ Type safety (TypeScript)
- ✅ Form validation (Zod)
- ✅ Safe external links (rel="noopener noreferrer")
- ✅ Protected routes
- ✅ Password requirements (8+ chars, uppercase, number, special char)

---

## 📚 Documentation Files

| File | Purpose | Best For |
|------|---------|----------|
| **SETUP_GUIDE.md** | Installation & deployment | Getting started |
| **CODE_INDEX.md** | File-by-file reference | Understanding structure |
| **TECHNICAL_REFERENCE.md** | APIs & code patterns | Development |
| **QUICK_START.md** | Code snippets | Finding examples |

---

## 🚀 Ready to Deploy?

### Deploy to Vercel (Recommended)
1. Push to GitHub
2. Go to https://vercel.com
3. Click "New Project"
4. Select your repository
5. Deploy (automatic!)

Your site will be live at `your-app.vercel.app`

### Deploy to Netlify
```bash
npm run build
netlify deploy --prod
```

See [SETUP_GUIDE.md#deployment](./SETUP_GUIDE.md#deployment) for more options.

---

## 🎓 Learning Resources

- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [shadcn/ui](https://ui.shadcn.com)
- [TypeScript](https://www.typescriptlang.org)

---

## 📝 Next Steps

1. **Read** [SETUP_GUIDE.md](./SETUP_GUIDE.md) to get running locally
2. **Explore** the app in your browser
3. **Check** [CODE_INDEX.md](./CODE_INDEX.md) to understand files
4. **Reference** [QUICK_START.md](./QUICK_START.md) for code snippets
5. **Customize** for your needs
6. **Deploy** to Vercel when ready

---

## 💡 Tips

- **Hot reload:** Changes auto-update in browser while dev server running
- **Mobile testing:** Use DevTools responsive mode (F12)
- **Debugging:** Check browser console for [v0] prefixed debug messages
- **Sample data:** Edit `data/sample-data.ts` to customize content
- **Adding pages:** Use `app/new-page/page.tsx` pattern

---

## 📞 Support

- **Getting started?** → [SETUP_GUIDE.md](./SETUP_GUIDE.md)
- **Need code examples?** → [QUICK_START.md](./QUICK_START.md)
- **Understanding components?** → [TECHNICAL_REFERENCE.md](./TECHNICAL_REFERENCE.md)
- **Finding a file?** → [CODE_INDEX.md](./CODE_INDEX.md)

---

## 📄 License

This project is open source and available under the MIT License.

---

**Built with [v0](https://v0.app) × [Next.js](https://nextjs.org)**

🎉 Happy building!

<a href="https://v0.app/chat/projects/prj_meN9EA2hb80xbOqoAGZAspIETxTb" alt="Open in v0"><img src="https://pdgvvgmkdvyeydso.public.blob.vercel-storage.com/open%20in%20kiro.svg?sanitize=true" /></a>
