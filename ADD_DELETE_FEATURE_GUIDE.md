# Add & Delete Feature Implementation Guide

## Overview

This guide explains the new add/delete feature that allows users to:
- **Add restaurants** without logging in
- **Add resources** without logging in  
- **Delete** restaurants and resources after logging in
- **Persistent storage** - changes persist across page reloads using localStorage

## How It Works

### Adding Items (No Login Required)

1. Click "Add Restaurant" or "Add Resource" button
2. Fill in the form with item details
3. Submit the form
4. Item is added to localStorage and appears immediately
5. Changes persist after page reload

### Deleting Items (Login Required)

1. Log in to your account
2. Find the restaurant or resource card
3. Delete button appears only when logged in
4. Click delete button
5. Confirm deletion in dialog
6. Item is removed from localStorage permanently
7. Changes persist after page reload

## Technical Architecture

### Storage System (`lib/storage.ts`)

```typescript
// Get all restaurants
getRestaurants(): Restaurant[]

// Add a new restaurant
addRestaurant(restaurant: Omit<Restaurant, 'id'>): Restaurant

// Delete a restaurant
deleteRestaurant(id: string): void

// Same functions for resources
getResources(): Resource[]
addResource(resource: Omit<Resource, 'id'>): Resource
deleteResource(id: string): void
```

### Components

**Forms:**
- `components/forms/add-restaurant-form.tsx` - Form to add restaurants
- `components/forms/add-resource-form.tsx` - Form to add resources

**Cards:**
- `components/cards/restaurant-card.tsx` - Shows delete button when logged in
- `components/cards/resource-card.tsx` - Shows delete button when logged in

**Directories:**
- `components/restaurants/restaurant-directory.tsx` - Uses storage utility + forms
- `components/resources/resource-directory.tsx` - Uses storage utility + forms

### Data Flow

```
Add Item:
User Form → addRestaurant/addResource → localStorage → Component Refresh → UI Update

Delete Item:
Delete Button → Confirmation → deleteRestaurant/deleteResource → localStorage → Component Refresh → UI Update

Page Reload:
App Starts → getRestaurants/getResources → Loads from localStorage → Displays Items
```

## Usage Examples

### Adding a Restaurant

```typescript
// In components/forms/add-restaurant-form.tsx
const newRestaurant = addRestaurant({
  name: 'My Pizza Place',
  description: 'Great pizza and pasta',
  cuisine: 'Italian',
  campus: 'Main Campus',
  priceRange: '$$',
  address: '123 Main St',
  hours: 'Mon-Sun 10am-10pm',
  tags: ['Pizza', 'Italian', 'Affordable'],
  image: '/images/restaurant-1.jpg',
  rating: 4.0,
  reviewCount: 0,
  phone: '(555) 123-4567',
  website: 'www.myplace.com',
  latitude: 40.8076,
  longitude: -73.9626,
})
```

### Deleting a Restaurant

```typescript
// In restaurant-directory.tsx
const handleDelete = (id: string) => {
  deleteRestaurant(id)  // Remove from localStorage
  setRestaurants(getRestaurants())  // Refresh list
}
```

## Authentication Check

Delete button only shows when user is logged in:

```typescript
{user && (
  <Button onClick={handleDelete} variant="destructive">
    <Trash2 className="h-4 w-4" />
    Delete
  </Button>
)}
```

## localStorage Keys

- `campusbite_restaurants` - Stores all restaurants (sample + user-added)
- `campusbite_resources` - Stores all resources (sample + user-added)

## Default Data

First time the app loads:
- Fetches sample data from `data/sample-data.ts`
- Stores in localStorage
- Subsequent loads use localStorage (no overwrite)

## ID Generation

New items get IDs like: `user-1234567890123`
- Format: `user-{timestamp}`
- Ensures unique IDs
- Distinguishes user-added from default items

## Testing

### Test Adding a Restaurant:

1. Go to `/restaurants`
2. Click "Add Restaurant"
3. Fill form: Name "Test Pizza", Description "Test", Address "123 Test St"
4. Click "Add Restaurant"
5. Should see toast: "Test Pizza added successfully!"
6. Card appears in directory
7. Reload page - item still there

### Test Deleting (Requires Login):

1. Sign up/login
2. Find a restaurant card
3. Delete button should appear
4. Click delete
5. Confirm in dialog
6. Card disappears
7. Toast shows deletion confirmation
8. Reload page - item still deleted

### Test Persistence:

1. Add multiple restaurants
2. Reload page (Ctrl+R)
3. All added restaurants still there
4. Delete one
5. Reload page
6. Deleted item is gone permanently

## Frontend Workflow

### Adding Item Workflow:

```
User → Form Modal → Validation → addRestaurant() → 
localStorage Update → Toast Notification → 
Component Refresh → UI Update
```

### Deleting Item Workflow:

```
Logged-in User → Delete Button → Confirmation Dialog → 
deleteRestaurant() → localStorage Update → 
Toast Notification → Component Refresh → UI Update
```

## localStorage Schema

```json
// campusbite_restaurants
[
  {
    "id": "1",
    "name": "The Campus Grill",
    "description": "...",
    "cuisine": "American",
    ...
  },
  {
    "id": "user-1705123456789",
    "name": "My Pizza Place",
    "description": "...",
    ...
  }
]

// campusbite_resources
[
  {
    "id": "1",
    "title": "Study Guide",
    "description": "...",
    ...
  }
]
```

## Hooks & Context Used

- `useAuth()` - Get current user (check if logged in)
- `useToast()` - Show success/error notifications
- `useState()` - Manage form state and dialog open/closed
- `useEffect()` - Load data on mount

## Error Handling

- Required fields validation (name, description, address)
- Toast shows errors
- Dialog confirms before deleting
- No deletion without login

## Performance Considerations

- localStorage is instant
- No API calls
- Component re-renders on change (local state)
- Works offline
- Data persists across browser sessions

## Limitations & Future Improvements

**Current (Mock):**
- Uses browser localStorage (not synced across devices)
- No user ownership tracking
- All users can delete any item (if logged in)
- No backend persistence

**Future (With Real Backend):**
- Move to Supabase/Firebase
- Track user ownership
- Only allow deletion of own items
- Sync across devices
- Backup & recovery
- Advanced filtering by creator

## Customization Options

### Change Add Button Text:

```typescript
<Button className="gap-2">
  <Plus className="h-4 w-4" />
  Create Restaurant  {/* Change this */}
</Button>
```

### Change Form Fields:

Edit `components/forms/add-restaurant-form.tsx`:
- Add/remove fields
- Change validation rules
- Modify submit behavior

### Change Delete Confirmation:

Edit dialog title/description in card components:

```typescript
<AlertDialogTitle>Delete {restaurant.name}?</AlertDialogTitle>
<AlertDialogDescription>
  Custom message here
</AlertDialogDescription>
```

## Troubleshooting

**Delete button not showing:**
- Ensure user is logged in
- Check auth context is working
- Verify `user` object is not null

**Items not persisting:**
- Check browser localStorage is enabled
- Verify keys match `RESTAURANTS_KEY` and `RESOURCES_KEY`
- Clear localStorage and restart if corrupted

**Form not submitting:**
- Check required fields are filled
- Look for validation errors in console
- Verify form has no JavaScript errors

**Toast not showing:**
- Ensure ToastProvider wraps app
- Check `useToast()` is called correctly
- Verify toast context exists

## Related Files

- `lib/storage.ts` - Core storage logic
- `contexts/auth-context.tsx` - Authentication
- `contexts/toast-context.tsx` - Notifications
- `components/forms/add-restaurant-form.tsx` - Add restaurant UI
- `components/forms/add-resource-form.tsx` - Add resource UI
- `components/cards/restaurant-card.tsx` - Restaurant display + delete
- `components/cards/resource-card.tsx` - Resource display + delete
- `components/restaurants/restaurant-directory.tsx` - Restaurant list
- `components/resources/resource-directory.tsx` - Resource list

## FAQ

**Q: Can I edit items after adding?**
A: Currently no. Delete and re-add to modify. Future version can add edit functionality.

**Q: Where is data stored?**
A: Browser localStorage. Works offline. Not synced across devices.

**Q: Can I delete anyone's items?**
A: Yes, if you're logged in. Future version will restrict to own items.

**Q: What if I clear browser data?**
A: All changes are lost. Use backup/export first.

**Q: Can I export my added items?**
A: Not built-in. Can extract from localStorage manually via console.

**Q: How do I reset to default data?**
A: Clear localStorage in DevTools → Application → Storage → Local Storage
