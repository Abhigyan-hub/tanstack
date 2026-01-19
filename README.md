# Room Finder & Roommate Application

A web application similar to MagicBricks that helps users find rental rooms and compatible roommates.

## Features

### Room Owner Dashboard
- Add new room listings with multiple images
- Edit existing listings
- Delete listings
- View all listings created by the owner
- Upload multiple room images (up to 10)
- Manage room details (location, price, property type, tenant preference, contact details, owner type)

## Tech Stack

- **Frontend**: React + TypeScript
- **Router**: TanStack Router
- **Styling**: Tailwind CSS
- **Backend**: Supabase (Authentication, Database, Storage)
- **Build Tool**: Vite
- **Notifications**: React Hot Toast

## Setup Instructions

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Supabase**
   - Create a `.env` file in the root directory
   - Add your Supabase credentials:
     ```
     VITE_SUPABASE_URL=your_supabase_url
     VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
     ```

3. **Set up Supabase Database**
   
   Create a table `room_listings` with the following schema:
   ```sql
   CREATE TABLE room_listings (
     id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
     owner_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
     title TEXT NOT NULL,
     location TEXT NOT NULL,
     price NUMERIC NOT NULL,
     property_type TEXT NOT NULL CHECK (property_type IN ('1 BHK', '2 BHK', '1 Bed', '2 Bed', '3 Bed')),
     tenant_type TEXT NOT NULL CHECK (tenant_type IN ('Bachelor', 'Family', 'Girls', 'Working professionals')),
     owner_type TEXT NOT NULL CHECK (owner_type IN ('Direct Owner', 'Agent')),
     contact_number TEXT NOT NULL,
     description TEXT,
     images TEXT[] DEFAULT '{}',
     created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
     updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
   );

   -- Enable Row Level Security
   ALTER TABLE room_listings ENABLE ROW LEVEL SECURITY;

   -- Policy: Users can only see their own listings
   CREATE POLICY "Users can view own listings" ON room_listings
     FOR SELECT USING (auth.uid() = owner_id);

   -- Policy: Users can insert their own listings
   CREATE POLICY "Users can insert own listings" ON room_listings
     FOR INSERT WITH CHECK (auth.uid() = owner_id);

   -- Policy: Users can update their own listings
   CREATE POLICY "Users can update own listings" ON room_listings
     FOR UPDATE USING (auth.uid() = owner_id);

   -- Policy: Users can delete their own listings
   CREATE POLICY "Users can delete own listings" ON room_listings
     FOR DELETE USING (auth.uid() = owner_id);
   ```

4. **Set up Supabase Storage**
   - Create a storage bucket named `room-images`
   - Set it to public or configure appropriate policies
   - Add policy for authenticated users to upload:
   ```sql
   CREATE POLICY "Authenticated users can upload images"
   ON storage.objects FOR INSERT
   TO authenticated
   WITH CHECK (bucket_id = 'room-images');

   CREATE POLICY "Public can view images"
   ON storage.objects FOR SELECT
   TO public
   USING (bucket_id = 'room-images');
   ```

5. **Run Development Server**
   ```bash
   npm run dev
   ```

6. **Build for Production**
   ```bash
   npm run build
   ```

## Project Structure

```
src/
├── lib/
│   └── supabase.ts          # Supabase client configuration
├── routes/
│   ├── __root.tsx           # Root route
│   ├── index.tsx            # Home page
│   ├── login.tsx            # Login page
│   ├── signup.tsx           # Signup page
│   └── room-owner/
│       ├── dashboard.tsx    # Room owner dashboard
│       ├── add-listing.tsx  # Add new listing
│       └── edit-listing.$id.tsx  # Edit listing
└── main.tsx                 # App entry point
```

## Routes

- `/` - Home page
- `/login` - Login page
- `/signup` - Signup page
- `/room-owner/dashboard` - Room owner dashboard (protected)
- `/room-owner/add-listing` - Add new room listing (protected)
- `/room-owner/edit-listing/:id` - Edit room listing (protected)

## Features Implemented

✅ Room Owner Dashboard with TanStack Router
✅ Add new room listings
✅ Upload multiple room images
✅ Edit room listings
✅ Delete room listings
✅ View all listings created by owner
✅ Responsive design with Tailwind CSS
✅ Supabase integration for authentication and database
✅ Image storage in Supabase Storage

## Future Enhancements

- Room Finder search functionality
- Roommate Finder feature
- Advanced search filters
- Admin panel
- OTP authentication with mobile number
- Google OAuth integration (partially implemented)
