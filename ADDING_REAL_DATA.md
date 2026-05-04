# 📍 Adding Real Data & Locations to CampusBite

This guide explains how to add real restaurants, locations, resources, and integrate with backend services.

---

## 📍 ADDING REAL RESTAURANTS WITH COORDINATES

### Step 1: Get Real Coordinates
Use Google Maps, Mapbox, or OpenStreetMap to get latitude/longitude.

**Option A: Google Maps**
1. Go to https://maps.google.com
2. Search for a restaurant
3. Right-click → "What's here"
4. Copy the coordinates (40.8076, -73.9626)

**Option B: OpenStreetMap**
1. Go to https://www.openstreetmap.org
2. Search for restaurant
3. Click on it → coordinates shown in URL bar

### Step 2: Update Restaurant Data

Edit `data/sample-data.ts`:

```typescript
{
  id: '1',
  name: 'Your Restaurant Name',
  description: 'Description here',
  cuisine: 'American',
  campus: 'Main Campus',
  priceRange: '$$',
  rating: 4.5,
  reviewCount: 128,
  image: '/images/restaurant-1.jpg',
  address: '123 University Ave, City, State 12345',
  hours: 'Mon-Sun 11am-10pm',
  tags: ['Burgers', 'Comfort Food'],
  featured: true,
  latitude: 40.8076,              // Add real latitude
  longitude: -73.9626,            // Add real longitude
  phone: '(555) 123-4567',        // Add phone number
  website: 'www.example.com',     // Add website
}
```

### Step 3: Add the Restaurant to the Array

```typescript
export const restaurants: Restaurant[] = [
  // ... existing restaurants
  {
    id: '7',
    name: 'Your New Restaurant',
    // ... rest of data
  },
]
```

### Step 4: Restart Dev Server
```bash
npm run dev
```

Your restaurant will appear on the Restaurants page!

---

## 🗺️ ADDING INTERACTIVE MAPS

### Option 1: Leaflet (Recommended - Easy, Free)

1. **Install Leaflet:**
```bash
npm install leaflet react-leaflet
```

2. **Create a Leaflet Map Component:**

```typescript
// components/maps/leaflet-map.tsx
'use client'

import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet'
import 'leaflet/dist/leaflet.css'
import type { Restaurant } from '@/data/sample-data'

interface LeafletMapProps {
  restaurants: Restaurant[]
  center?: [number, number]
  zoom?: number
}

export function LeafletMap({
  restaurants,
  center = [40.8076, -73.9626],
  zoom = 15,
}: LeafletMapProps) {
  return (
    <MapContainer center={center} zoom={zoom} style={{ height: '400px', width: '100%' }}>
      <TileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
      />
      {restaurants.map((restaurant) => (
        restaurant.latitude && restaurant.longitude && (
          <Marker key={restaurant.id} position={[restaurant.latitude, restaurant.longitude]}>
            <Popup>
              <div>
                <h3 className="font-bold">{restaurant.name}</h3>
                <p>{restaurant.address}</p>
              </div>
            </Popup>
          </Marker>
        )
      ))}
    </MapContainer>
  )
}
```

3. **Use in Restaurant Detail Page:**

```typescript
// components/restaurants/restaurant-detail.tsx
import { LeafletMap } from '@/components/maps/leaflet-map'

export function RestaurantDetail({ restaurant }: RestaurantDetailProps) {
  return (
    <div>
      {/* ... existing content */}
      
      {restaurant.latitude && restaurant.longitude && (
        <div className="mt-8">
          <h2 className="font-serif text-2xl font-bold mb-4">Location</h2>
          <LeafletMap restaurants={[restaurant]} center={[restaurant.latitude, restaurant.longitude]} />
        </div>
      )}
    </div>
  )
}
```

### Option 2: Mapbox (Advanced - More Features, Requires API Key)

1. **Sign up for free Mapbox account:**
   https://account.mapbox.com/auth/signup

2. **Install Mapbox GL:**
```bash
npm install mapbox-gl react-map-gl
```

3. **Create component:**
```typescript
// components/maps/mapbox-map.tsx
'use client'

import Map, { Marker, Popup } from 'react-map-gl'
import 'mapbox-gl/dist/mapbox-gl.css'
import type { Restaurant } from '@/data/sample-data'

export function MapboxMap({ restaurants }: { restaurants: Restaurant[] }) {
  return (
    <Map
      initialViewState={{
        longitude: -73.9626,
        latitude: 40.8076,
        zoom: 15,
      }}
      style={{ width: '100%', height: '400px' }}
      mapStyle="mapbox://styles/mapbox/streets-v12"
      mapboxAccessToken={process.env.NEXT_PUBLIC_MAPBOX_TOKEN}
    >
      {restaurants.map(
        (restaurant) =>
          restaurant.latitude &&
          restaurant.longitude && (
            <Marker
              key={restaurant.id}
              longitude={restaurant.longitude}
              latitude={restaurant.latitude}
            >
              <Popup>{restaurant.name}</Popup>
            </Marker>
          )
      )}
    </Map>
  )
}
```

4. **Add environment variable:**
```bash
# .env.local
NEXT_PUBLIC_MAPBOX_TOKEN=your_token_here
```

---

## 💾 INTEGRATING WITH A REAL BACKEND

### Option 1: Supabase (Recommended)

**Step 1: Create Supabase Account**
- Go to https://supabase.com
- Sign up (free tier available)
- Create a new project

**Step 2: Create Restaurants Table**
```sql
CREATE TABLE restaurants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  description TEXT,
  cuisine TEXT,
  campus TEXT,
  price_range TEXT,
  rating FLOAT,
  review_count INT,
  address TEXT,
  hours TEXT,
  latitude FLOAT,
  longitude FLOAT,
  phone TEXT,
  website TEXT,
  image_url TEXT,
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  restaurant_id UUID REFERENCES restaurants(id),
  user_id UUID,
  rating INT,
  title TEXT,
  content TEXT,
  created_at TIMESTAMP DEFAULT now()
);
```

**Step 3: Fetch from Supabase**
```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

export async function fetchRestaurants() {
  const { data, error } = await supabase
    .from('restaurants')
    .select('*')
  
  if (error) throw error
  return data
}
```

**Step 4: Use in Your App**
```typescript
// app/restaurants/page.tsx
import { fetchRestaurants } from '@/lib/supabase'

export default async function RestaurantsPage() {
  const restaurants = await fetchRestaurants()
  
  return (
    <div>
      {restaurants.map((restaurant) => (
        <RestaurantCard key={restaurant.id} restaurant={restaurant} />
      ))}
    </div>
  )
}
```

### Option 2: Firebase

**Step 1: Create Firebase Project**
- Go to https://firebase.google.com
- Create new project
- Enable Firestore database

**Step 2: Setup Firebase**
```bash
npm install firebase
```

**Step 3: Initialize Firebase**
```typescript
// lib/firebase.ts
import { initializeApp } from 'firebase/app'
import { getFirestore } from 'firebase/firestore'

const firebaseConfig = {
  apiKey: process.env.NEXT_PUBLIC_FIREBASE_API_KEY,
  projectId: process.env.NEXT_PUBLIC_FIREBASE_PROJECT_ID,
  // ... other config
}

const app = initializeApp(firebaseConfig)
export const db = getFirestore(app)
```

**Step 4: Fetch Data**
```typescript
import { collection, getDocs } from 'firebase/firestore'
import { db } from '@/lib/firebase'

export async function fetchRestaurants() {
  const querySnapshot = await getDocs(collection(db, 'restaurants'))
  return querySnapshot.docs.map(doc => ({
    id: doc.id,
    ...doc.data()
  }))
}
```

### Option 3: REST API

**Step 1: Create Your Own Backend**
```bash
# Using Express, Django, or any framework
npm install express
```

**Step 2: Create API Endpoint**
```typescript
// server.js
app.get('/api/restaurants', async (req, res) => {
  const restaurants = await db.query('SELECT * FROM restaurants')
  res.json(restaurants)
})
```

**Step 3: Fetch in Next.js**
```typescript
export async function fetchRestaurants() {
  const response = await fetch('https://your-api.com/api/restaurants')
  return response.json()
}
```

---

## 📚 ADDING REAL RESOURCES

### Update Resource Data

Edit `data/sample-data.ts`:

```typescript
export const resources: Resource[] = [
  {
    id: '1',
    title: 'Your Resource Title',
    description: 'Description of the resource',
    category: 'study-guide', // study-guide, career, housing, finance, wellness
    author: 'Your Name',
    createdAt: '2024-01-20',
    views: 1250,
    link: 'https://example.com/resource',  // External link
  },
  // ... more resources
]
```

### Connect Resources from Supabase

```typescript
// lib/supabase.ts
export async function fetchResources() {
  const { data, error } = await supabase
    .from('resources')
    .select('*')
  
  if (error) throw error
  return data
}
```

---

## 🖼️ UPLOADING RESTAURANT IMAGES

### Option 1: Using Vercel Blob Storage

```bash
npm install @vercel/blob
```

```typescript
// lib/blob.ts
import { put } from '@vercel/blob'

export async function uploadImage(file: File) {
  const blob = await put(file.name, file, {
    access: 'public',
  })
  return blob.url
}
```

### Option 2: Using Supabase Storage

```typescript
// lib/supabase.ts
export async function uploadImage(file: File) {
  const { data, error } = await supabase
    .storage
    .from('restaurant-images')
    .upload(`public/${file.name}`, file)
  
  if (error) throw error
  return data.path
}
```

### Option 3: Using Cloudinary (Free)

1. Sign up: https://cloudinary.com
2. Install: `npm install next-cloudinary`
3. Use in forms to upload

---

## 🔐 AUTHENTICATION WITH REAL DATA

### Using Supabase Auth

```bash
npm install @supabase/supabase-js
```

```typescript
// contexts/auth-context.tsx
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'

export function AuthProvider() {
  const [user, setUser] = useState(null)

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      setUser(session?.user ?? null)
    })

    supabase.auth.onAuthStateChange((_event, session) => {
      setUser(session?.user ?? null)
    })
  }, [])

  return <>{/* ... */}</>
}
```

---

## 📊 REAL-TIME UPDATES

### Supabase Realtime

```typescript
// Watch for restaurant changes
supabase
  .channel('restaurants')
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'restaurants' },
    (payload) => {
      console.log('Restaurant changed:', payload)
      // Update state/refetch data
    }
  )
  .subscribe()
```

---

## ⚡ QUICK INTEGRATION CHECKLIST

- [ ] Get real restaurant coordinates (Google Maps)
- [ ] Update `data/sample-data.ts` with real data
- [ ] Choose backend: Supabase / Firebase / REST API / Other
- [ ] Create database tables
- [ ] Setup environment variables
- [ ] Create fetch functions
- [ ] Replace mock data with real API calls
- [ ] Test with real data
- [ ] Setup image uploads
- [ ] Deploy to production

---

## 🔗 USEFUL LINKS

- **Google Maps Coordinates:** https://maps.google.com
- **OpenStreetMap:** https://www.openstreetmap.org
- **Supabase Docs:** https://supabase.com/docs
- **Firebase Docs:** https://firebase.google.com/docs
- **Leaflet Maps:** https://leafletjs.com
- **Mapbox:** https://docs.mapbox.com
- **Vercel Blob:** https://vercel.com/docs/storage/vercel-blob
- **Cloudinary:** https://cloudinary.com/documentation

---

## 🆘 TROUBLESHOOTING

**Q: Coordinates not showing on map?**
A: Make sure latitude and longitude are valid numbers (-90 to 90 for lat, -180 to 180 for lng)

**Q: Images not loading from Supabase?**
A: Check storage bucket permissions are set to "public"

**Q: API calls timing out?**
A: Add error handling and retry logic

**Q: Environment variables not working?**
A: Make sure they start with `NEXT_PUBLIC_` if used in frontend

---

## 📝 NEXT STEPS

1. Choose which backend to use (Supabase recommended)
2. Set up the database
3. Add real restaurant data
4. Implement image uploads
5. Test everything
6. Deploy!

Happy coding!
