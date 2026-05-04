# 📥 How to Download & Use CampusBite Locally

Complete step-by-step instructions for downloading the code and working with it on your computer.

---

## 📥 Download Options

### Option 1: Download from v0 (Easiest for Beginners)

1. Go to https://v0.app
2. Open the CampusBite project
3. Click the **three dots menu (⋯)** in the top right
4. Select **"Download ZIP"**
5. Extract the ZIP file to a folder on your computer
6. You now have all the code!

### Option 2: Clone from GitHub (Better for Version Control)

```bash
# Copy this command and paste in your terminal
git clone https://github.com/taj13th/v0-campus-demo00last.git campusbite
cd campusbite
```

### Option 3: Start Fresh with Create Next App

If you want to set up manually:

```bash
# Create new Next.js app
npx create-next-app@latest campusbite --typescript --tailwind

# Copy code files from downloaded version
# Into your new project
```

---

## 🖥️ System Requirements

Before proceeding, ensure you have:

- **Node.js 18+** → Download from https://nodejs.org
  - Check version: `node --version`
- **npm** (comes with Node.js)
  - Check version: `npm --version`
- **Code Editor** (recommended: VS Code from https://code.visualstudio.com)
- **Git** (optional, for version control)

---

## ⚙️ Setup Steps

### Step 1: Open Terminal/Command Prompt

**Windows:**
- Press `Windows + R`
- Type `cmd` and press Enter

**Mac/Linux:**
- Press `Cmd + Space`
- Type `terminal` and press Enter

### Step 2: Navigate to Project Folder

```bash
cd /path/to/campusbite
```

Replace `/path/to/campusbite` with the actual path where you downloaded the code.

**Example:**
```bash
# Windows
cd C:\Users\YourName\Downloads\campusbite

# Mac
cd ~/Downloads/campusbite

# Linux
cd ~/Downloads/campusbite
```

### Step 3: Install Dependencies

```bash
npm install
```

This downloads all required packages (takes 1-2 minutes).

You should see a `node_modules` folder created automatically.

### Step 4: Start Development Server

```bash
npm run dev
```

You should see output like:
```
> next dev

  ▲ Next.js 15.x.x

  - Local:        http://localhost:3000
```

### Step 5: Open in Browser

Open your web browser and go to:
```
http://localhost:3000
```

**The CampusBite website is now running locally!** 🎉

---

## 📂 Understanding the Downloaded Code

After extraction, you'll see a folder structure like:

```
campusbite/
├── app/                    # All pages live here
├── components/             # Reusable React components
├── contexts/               # State management
├── data/                   # Sample restaurant data
├── public/                 # Images and assets
├── package.json            # Project configuration
├── next.config.ts          # Next.js settings
├── tailwind.config.ts      # Design system
├── README.md               # Overview (you are here)
├── SETUP_GUIDE.md          # Detailed setup guide
├── CODE_INDEX.md           # File reference
├── TECHNICAL_REFERENCE.md  # API documentation
└── QUICK_START.md          # Code snippets
```

---

## ✏️ How to Edit Files

### Using VS Code (Recommended)

1. **Open the project:**
   - Click File → Open Folder
   - Select your `campusbite` folder
   - Click "Open"

2. **Browse files:**
   - Left sidebar shows all files
   - Click any file to open and edit

3. **Make changes:**
   - Edit the file content
   - Save with `Ctrl+S` (Windows) or `Cmd+S` (Mac)

4. **See changes:**
   - Browser automatically reloads
   - Your changes appear instantly

### File Locations for Common Edits

| What to Edit | File Location |
|--------------|---------------|
| Home page content | `app/page.tsx` |
| Navigation menu | `components/layout/navbar.tsx` |
| Footer | `components/layout/footer.tsx` |
| Colors | `app/globals.css` |
| Sample restaurants | `data/sample-data.ts` |
| Restaurant page | `app/restaurants/page.tsx` |
| About page | `app/about/page.tsx` |

---

## 🔧 Common Edits

### Change Home Page Title

1. Open `app/page.tsx`
2. Find the line with the title
3. Change the text
4. Save (Ctrl+S)
5. Refresh browser → Changes appear!

### Add a New Restaurant

1. Open `data/sample-data.ts`
2. Find the `restaurants` array
3. Add a new restaurant object:

```typescript
{
  id: "7",
  name: "Your Restaurant",
  cuisine: "Cuisine Type",
  campus: "North Campus",
  address: "123 Street",
  phone: "555-0100",
  website: "example.com",
  // ... more fields
}
```

4. Save and refresh browser → New restaurant appears!

### Change Brand Colors

1. Open `app/globals.css`
2. Find `:root {` section
3. Change color values:

```css
:root {
  --primary: 0 78% 63%;      /* Change this (Coral) */
  --secondary: 240 47% 23%;  /* Change this (Navy) */
  --accent: 43 100% 77%;     /* Change this (Cream) */
}
```

4. Save → Browser updates with new colors!

### Add Navigation Link

1. Open `components/layout/navbar.tsx`
2. Find the `navItems` array
3. Add new link:

```typescript
const navItems = [
  { href: "/", label: "Home" },
  { href: "/restaurants", label: "Restaurants" },
  { href: "/my-new-page", label: "New Page" },  // Add this
];
```

4. Create new page at `app/my-new-page/page.tsx`
5. Save → New link appears in navbar!

---

## 🧪 Testing Features

### Test Sign Up
1. Click "Sign In" in top right
2. Click "Don't have an account? Sign up"
3. Fill in the form:
   - Email: `test@example.com`
   - Password: `Test123!@#`
   - Full Name: `John Doe`
   - Campus: `North Campus`
4. Click "Sign Up"
5. You're logged in! Check profile page

### Test Forms
1. Go to "Contact" page
2. Fill in contact form
3. Submit → Success message appears
4. Try "Submit Review" page (requires login)

### Test Mobile View
1. Press F12 to open DevTools
2. Click phone icon (toggle device mode)
3. Select a mobile device
4. Resize and test responsive design

---

## 🚀 Deploy Your Edited Version

Once you've customized the code, deploy it for free:

### Deploy to Vercel (Easiest)

1. **Create GitHub account** (if you don't have one)
   - Go to https://github.com
   - Sign up for free

2. **Push code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/campusbite.git
   git push -u origin main
   ```

3. **Deploy on Vercel:**
   - Go to https://vercel.com
   - Click "New Project"
   - Click "Import from GitHub"
   - Select your `campusbite` repository
   - Click "Deploy"
   - Your site is live! 🎉

Your website is now accessible at:
```
https://campusbite-yourname.vercel.app
```

### Deploy to Netlify

1. **Install Netlify CLI:**
   ```bash
   npm install -g netlify-cli
   ```

2. **Deploy:**
   ```bash
   netlify deploy --prod
   ```

3. **Follow prompts** to connect your account

Your site will be live at a Netlify URL.

---

## 🐛 Troubleshooting

### Issue: "Port 3000 already in use"

**Solution:**
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:3000 | xargs kill -9
```

Then try `npm run dev` again.

### Issue: "npm: command not found"

**Solution:** Node.js not installed
1. Download from https://nodejs.org
2. Install it
3. Restart terminal
4. Try `npm --version` to verify

### Issue: Changes not showing up

**Solution:**
1. Save the file (Ctrl+S)
2. Dev server is still running (see terminal)
3. Refresh browser (F5 or Cmd+R)
4. Check for errors in browser console (F12)

### Issue: "Module not found" error

**Solution:**
1. Stop dev server (Ctrl+C in terminal)
2. Run `npm install` again
3. Start server again with `npm run dev`

---

## 📚 File Reference Guide

### Must-Know Files

**`package.json`** - Project config and dependencies
- Lists all packages the app needs
- Defines `npm run dev`, `npm run build` scripts

**`app/layout.tsx`** - Root layout wrapper
- Sets page title, fonts, providers
- Wraps all pages

**`app/globals.css`** - Global styles
- Color variables
- Font imports
- Global CSS

**`tailwind.config.ts`** - Design system
- Tailwind configuration
- Theme customization

**`data/sample-data.ts`** - Sample data
- All restaurants, resources, testimonials
- Edit this to change sample content

---

## 🎯 Next Steps

### Phase 1: Exploration
1. ✅ Download the code
2. ✅ Run `npm install`
3. ✅ Start dev server with `npm run dev`
4. ✅ Explore all pages in browser
5. ✅ Check mobile responsiveness

### Phase 2: Learning
1. ✅ Read [README.md](./README.md) - Overview
2. ✅ Read [SETUP_GUIDE.md](./SETUP_GUIDE.md) - Detailed setup
3. ✅ Read [CODE_INDEX.md](./CODE_INDEX.md) - File structure
4. ✅ Check [QUICK_START.md](./QUICK_START.md) - Code examples

### Phase 3: Customization
1. ✅ Edit sample data (`data/sample-data.ts`)
2. ✅ Change colors (`app/globals.css`)
3. ✅ Update navigation (`components/layout/navbar.tsx`)
4. ✅ Add new pages (`app/new-page/page.tsx`)
5. ✅ Edit form fields and validation

### Phase 4: Deployment
1. ✅ Create GitHub account
2. ✅ Push code to GitHub
3. ✅ Connect to Vercel
4. ✅ Deploy with one click
5. ✅ Share your live website!

---

## 💡 Pro Tips

### Auto-Save in VS Code
- Install "Auto Save" extension
- Files save automatically on change

### Open in Browser Faster
- Keep terminal open while editing
- Use `http://localhost:3000` shortcut
- Browser refresh (F5) shows changes instantly

### Test Across Devices
- Use DevTools responsive mode (F12)
- Test on actual mobile if possible
- Check landscape and portrait

### Use TypeScript
- Hover over variables to see types
- Editor catches errors before running
- Much safer than JavaScript

### Learn by Example
- Check existing components in `components/`
- Copy patterns you like
- Modify for your needs

---

## 📱 Mobile Testing

### Test on Phone

1. **Find your computer's IP:**
   ```bash
   # Windows
   ipconfig
   # Look for "IPv4 Address" like 192.168.x.x
   
   # Mac/Linux
   ifconfig
   # Look for "inet" address
   ```

2. **Open on phone:**
   - Get your IP from above
   - On phone, open browser
   - Go to `http://YOUR_IP:3000`
   - You can now test on actual phone!

---

## 🎓 Learning Resources

As you work with the code, these resources will help:

- **Next.js Docs:** https://nextjs.org/docs
- **React Docs:** https://react.dev
- **Tailwind CSS:** https://tailwindcss.com/docs
- **TypeScript:** https://www.typescriptlang.org/docs
- **shadcn/ui:** https://ui.shadcn.com

---

## ✨ Summary

| Step | Command |
|------|---------|
| **1. Download** | Click v0 menu → "Download ZIP" |
| **2. Extract** | Unzip the file to your computer |
| **3. Terminal** | Open terminal/cmd in project folder |
| **4. Install** | `npm install` |
| **5. Start** | `npm run dev` |
| **6. Edit** | Edit files in VS Code |
| **7. View** | Open http://localhost:3000 |
| **8. Deploy** | Push to GitHub → Deploy to Vercel |

---

**You now have everything needed to work with CampusBite locally!**

For detailed reference on specific tasks, check:
- [SETUP_GUIDE.md](./SETUP_GUIDE.md) - Complete setup guide
- [QUICK_START.md](./QUICK_START.md) - Code examples
- [CODE_INDEX.md](./CODE_INDEX.md) - File reference
- [TECHNICAL_REFERENCE.md](./TECHNICAL_REFERENCE.md) - API docs

Happy coding! 🚀
