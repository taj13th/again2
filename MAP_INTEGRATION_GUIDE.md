# 🗺️ MAP INTEGRATION GUIDE

This guide explains how to add interactive maps to CampusBite using Leaflet or Mapbox.

---

## 🚀 QUICK START: Add Interactive Maps

### Option 1: Simple Canvas Map (Already Included)

The app includes a basic canvas-based map that works out of the box:

**View It:**
1. Go to Restaurants page
2. Click on any restaurant
3. Scroll down to "Location on Map"
4. You'll see the canvas map with restaurant locations

**How It Works:**
- Coordinates plotted on canvas
- Shows all restaurants when viewing multiple
- Works without API keys

**Limitations:**
- Not interactive (can't pan/zoom)
- For production, use Leaflet or Mapbox

---

### Option 2: Leaflet Maps (Recommended - Free, Easy)

Leaflet is the easiest way to add real interactive maps.

#### Step 1: Install Packages

```bash
npm install leaflet react-leaflet
```

#### Step 2: Update Layout for Leaflet CSS

Edit `app/layout.tsx`:

```typescript
import 'leaflet/dist/leaflet.css'
```

#### Step 3: Use Leaflet Map Component

The component is already partially set up. To use it:

```typescript
// In any page, e.g., app/restaurants/page.tsx

import { LeafletMap } from '@/components/maps/leaflet-map'
import { restaurants } from '@/data/sample-data'

export default function RestaurantsPage() {
  return (
    <div>
      <h1>Restaurants Near You</h1>
      <LeafletMap restaurants={restaurants} />
    </div>
  )
}
```

#### Step 4: Replace Canvas Map in Restaurant Detail

Edit `components/restaurants/restaurant-detail.tsx`:

```typescript
import { LeafletMap } from '@/components/maps/leaflet-map'

// In the JSX:
{restaurant.latitude && restaurant.longitude && (
  <div>
    <h2 className="font-serif text-2xl font-bold text-foreground mb-4">
      Location on Map
    </h2>
    <LeafletMap 
      restaurants={[restaurant]} 
      center={[restaurant.latitude, restaurant.longitude]}
      zoom={16}
    />
  </div>
)}
```

---

### Option 3: Mapbox GL (Advanced - More Features)

For more advanced features like custom styles, satellite imagery, etc.

#### Step 1: Create Mapbox Account

1. Go to https://account.mapbox.com/auth/signup
2. Sign up (free tier available)
3. Copy your access token

#### Step 2: Install Mapbox GL

```bash
npm install mapbox-gl react-map-gl
```

#### Step 3: Create Environment Variable

Create `.env.local`:

```bash
NEXT_PUBLIC_MAPBOX_TOKEN=your_token_from_mapbox
```

#### Step 4: Create Mapbox Component

```typescript
// components/maps/mapbox-map.tsx
'use client'

import { useState } from 'react'
import Map, { Marker, Popup } from 'react-map-gl'
import 'mapbox-gl/dist/mapbox-gl.css'
import type { Restaurant } from '@/data/sample-data'

interface MapboxMapProps {
  restaurants: Restaurant[]
  center?: [number, number]
  zoom?: number
}

export function MapboxMapComponent({
  restaurants,
  center = [-73.9626, 40.8076],
  zoom = 15,
}: MapboxMapProps) {
  const [popupInfo, setPopupInfo] = useState<Restaurant | null>(null)

  return (
    <Map
      initialViewState={{
        longitude: center[0],
        latitude: center[1],
        zoom: zoom,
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
              onClick={(e) => {
                e.originalEvent.stopPropagation()
                setPopupInfo(restaurant)
              }}
              color="#F96167"
            >
              {popupInfo?.id === restaurant.id && (
                <Popup
                  anchor="bottom"
                  longitude={Number(restaurant.longitude)}
                  latitude={Number(restaurant.latitude)}
                  onClose={() => setPopupInfo(null)}
                >
                  <div className="p-2">
                    <h3 className="font-bold">{restaurant.name}</h3>
                    <p className="text-sm">{restaurant.address}</p>
                    <p className="text-sm">⭐ {restaurant.rating}</p>
                  </div>
                </Popup>
              )}
            </Marker>
          )
      )}
    </Map>
  )
}
```

#### Step 5: Use in Your App

```typescript
import { MapboxMapComponent } from '@/components/maps/mapbox-map'

<MapboxMapComponent restaurants={restaurants} />
```

---

## 📊 COMPARISON: Canvas vs Leaflet vs Mapbox

| Feature | Canvas | Leaflet | Mapbox |
|---------|--------|---------|--------|
| **Interactive** | No | Yes ✓ | Yes ✓ |
| **API Key** | None | None | Required |
| **Cost** | Free | Free | Free (250k requests/month) |
| **Ease** | Very Easy | Easy | Medium |
| **Customization** | Limited | Good | Excellent |
| **Zoom/Pan** | No | Yes | Yes |
| **Satellite View** | No | No | Yes |
| **3D Support** | No | No | Yes |
| **Mobile** | Yes | Yes | Yes |
| **Best For** | Demo | Production | Enterprise |

**Recommendation:** Use Leaflet for most apps (free, easy, open source)

---

## 🎯 ADDING REAL RESTAURANT LOCATIONS

### Get Coordinates from Google Maps

1. Open https://maps.google.com
2. Search for a restaurant
3. Right-click on location
4. Select "What's here"
5. Coordinates appear (click to copy)

### Update Restaurant Data

Edit `data/sample-data.ts`:

```typescript
{
  id: '7',
  name: 'Your Restaurant',
  latitude: 40.7128,      // From Google Maps
  longitude: -74.0060,    // From Google Maps
  // ... other fields
}
```

### Verify Coordinates Work

1. Add restaurant to data
2. Restart dev server
3. Go to restaurant detail page
4. Map should show new location

---

## 🔍 DEBUGGING MAP ISSUES

### Issue: Map not showing

**Check:**
1. Coordinates are numbers: `typeof latitude === 'number'`
2. Latitude between -90 and 90
3. Longitude between -180 and 180

```typescript
// Check coordinates
console.log('[v0] Restaurant coords:', {
  lat: restaurant.latitude,
  lng: restaurant.longitude,
})
```

### Issue: Mapbox token invalid

**Fix:**
1. Copy token from https://account.mapbox.com/tokens
2. Add to `.env.local`
3. Restart dev server
4. Check in browser DevTools (F12 → Network)

### Issue: Leaflet CSS not loading

**Fix:**
```typescript
// In app/layout.tsx
import 'leaflet/dist/leaflet.css'
```

### Issue: Markers not showing

**Check:**
```typescript
// Make sure coordinates are in bounds
if (restaurant.latitude && restaurant.longitude) {
  if (restaurant.latitude >= -90 && restaurant.latitude <= 90) {
    // Should show
  }
}
```

---

## 📍 ADDING LOCATION SEARCH

Allow users to find nearby restaurants:

```typescript
// lib/geo.ts
export function calculateDistance(
  lat1: number,
  lon1: number,
  lat2: number,
  lon2: number
) {
  const R = 3959 // Earth radius in miles
  const dLat = ((lat2 - lat1) * Math.PI) / 180
  const dLon = ((lon2 - lon1) * Math.PI) / 180
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos((lat1 * Math.PI) / 180) *
      Math.cos((lat2 * Math.PI) / 180) *
      Math.sin(dLon / 2) *
      Math.sin(dLon / 2)
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
  return R * c
}

// Usage:
const distance = calculateDistance(
  userLat,
  userLon,
  restaurant.latitude,
  restaurant.longitude
)
```

---

## 🌍 GEOLOCATION (Get User's Location)

```typescript
// hooks/useUserLocation.ts
'use client'

import { useEffect, useState } from 'react'

export function useUserLocation() {
  const [location, setLocation] = useState<{
    latitude: number
    longitude: number
  } | null>(null)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    if (!navigator.geolocation) {
      setError('Geolocation not supported')
      return
    }

    navigator.geolocation.getCurrentPosition(
      (position) => {
        setLocation({
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
        })
      },
      (err) => {
        setError(err.message)
      }
    )
  }, [])

  return { location, error }
}
```

**Usage:**
```typescript
'use client'

import { useUserLocation } from '@/hooks/useUserLocation'
import { LeafletMap } from '@/components/maps/leaflet-map'

export default function NearbyPage() {
  const { location, error } = useUserLocation()

  if (!location) return <div>Finding your location...</div>

  return (
    <LeafletMap
      restaurants={restaurants}
      center={[location.latitude, location.longitude]}
      zoom={16}
    />
  )
}
```

---

## 📡 REAL-TIME LOCATION UPDATES

Show restaurants being added in real-time (with Supabase):

```typescript
useEffect(() => {
  const subscription = supabase
    .channel('restaurants')
    .on('postgres_changes', { event: 'INSERT', schema: 'public', table: 'restaurants' }, (payload) => {
      setRestaurants((prev) => [...prev, payload.new])
    })
    .subscribe()

  return () => {
    subscription.unsubscribe()
  }
}, [])
```

---

## 🎨 CUSTOMIZING MAP APPEARANCE

### Leaflet Custom Markers

```typescript
import L from 'leaflet'

const customIcon = L.icon({
  iconUrl: '/images/marker.png',
  shadowUrl: '/images/shadow.png',
  iconSize: [25, 41],
  iconAnchor: [12, 41],
  popupAnchor: [1, -34],
})

<Marker position={[lat, lng]} icon={customIcon}>
  <Popup>Restaurant Name</Popup>
</Marker>
```

### Mapbox Custom Styles

```typescript
mapStyle="mapbox://styles/mapbox/dark-v11"
// Options: streets-v12, outdoors-v12, light-v11, dark-v11, satellite-v9
```

---

## ✅ COMPLETE CHECKLIST

- [ ] Choose map library (Canvas / Leaflet / Mapbox)
- [ ] Install dependencies if needed
- [ ] Add coordinates to restaurants
- [ ] Create map component
- [ ] Add map to restaurant detail page
- [ ] Add map to restaurants listing page
- [ ] Test map interactions
- [ ] Add geolocation feature
- [ ] Test on mobile
- [ ] Deploy and verify

---

## 📚 RESOURCES

- **Leaflet Docs:** https://leafletjs.com/reference.html
- **React-Leaflet Docs:** https://react-leaflet.js.org/
- **Mapbox Docs:** https://docs.mapbox.com/
- **Get Coordinates:** https://maps.google.com
- **Test Locations:** https://www.openstreetmap.org

---

**Next Step:** Choose your map library and implement!
