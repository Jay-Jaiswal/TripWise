# TripWise - Social Travel Planning Platform ✈️

<div align="center">
  <h3>Your next adventure starts here</h3>
  <p>A modern, intuitive mobile app for travelers who want to explore the world and connect with fellow adventurers.</p>
  
  ![React Native](https://img.shields.io/badge/React_Native-0.81-blue)
  ![Expo](https://img.shields.io/badge/Expo-54.0-black)
  ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-green)
  ![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue)
</div>

## 🌟 Features

### 🎯 Core Features
- **Smart Budget Planning**: Input your budget and get personalized destination recommendations
- **Visual Destination Discovery**: Browse beautiful destination cards with cost breakdowns
- **Detailed Trip Information**: View hotels, transport options, and travel groups
- **Trip Management**: Save favorite destinations to your profile

### 👥 Social Features
- **Travel Groups**: Join or create travel groups for any destination
- **Community Feed**: Share trip photos and experiences with other travelers
- **Real-time Interactions**: Like and comment on community posts
- **User Profiles**: Username-based system with saved trips and group memberships

### 🎨 User Experience
- **High-Contrast UI**: Bold, readable text with Material Design 3
- **Smooth Navigation**: Tab-based navigation with Expo Router
- **Real-time Updates**: Live data syncing with Supabase
- **Image Uploads**: Share photos from your trips

## 🛠️ Tech Stack

### Frontend
- **Framework**: React Native 0.81 with Expo 54
- **Language**: TypeScript 5.9
- **UI Library**: React Native Paper 5.14 (Material Design 3)
- **Navigation**: Expo Router 6.0 (file-based routing)
- **State Management**: React Hooks (useState, useEffect)
- **Image Handling**: expo-image-picker, expo-image
- **Storage**: @react-native-async-storage/async-storage

### Backend & Database
- **BaaS**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth (Email/Password + Username)
- **Database**: PostgreSQL 15+ with Row Level Security (RLS)
- **Real-time**: Supabase Realtime subscriptions
- **Storage**: Supabase Storage (for post images)
- **API**: @supabase/supabase-js 2.75

### UI Components
- React Native Paper (Cards, Buttons, TextInput, Chips, etc.)
- expo-linear-gradient (for gradients)
- react-native-tab-view (for tab navigation)
- @expo/vector-icons (Material icons)

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Expo Go** app (for testing on physical device)
- **Supabase Account** (free tier works great!)

### Step 1: Clone & Install

```bash
# Clone the repository
git clone <repository-url>
cd TripWise

# Install dependencies
npm install
```

### Step 2: Supabase Setup

1. **Create a Supabase Project**
   - Go to [supabase.com](https://supabase.com)
   - Create a new project
   - Copy your project URL and anon key

2. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
   ```

3. **Initialize Database**
   
   Run these SQL scripts in Supabase SQL Editor (in order):
   
   ```bash
   # 1. Create all tables and policies
   RESET_DATABASE.sql
   
   # 2. Add sample travel groups (optional)
   ADD_SAMPLE_GROUPS.sql
   ```

### Step 3: Run the App

```bash
# Start the development server
npm start

# Or use specific platform commands:
npm run android    # Android emulator
npm run ios        # iOS simulator
npm run web        # Web browser
```

### Step 4: Test on Device

1. Install **Expo Go** from App Store or Google Play
2. Scan the QR code shown in terminal
3. App will load on your phone!

### Step 5: Create an Account

1. Open the app
2. Click "Sign Up"
3. Enter email, username, and password
4. Start exploring!

## 📱 App Screens & Features

### 🔐 Authentication (`app/auth.tsx`)
- Login/Signup with email and username
- Password-based authentication
- Remember me functionality
- Auto-login on app restart
- Username stored in AsyncStorage

### 🏠 Home - Budget Planning (`app/(tabs)/index.tsx`)
- Interactive budget slider
- Currency selection (INR, USD, EUR, GBP)
- Real-time destination filtering
- Visual budget range display

### 🔍 Explore - Destinations (`app/(tabs)/explore.tsx`)
- Browse all destinations
- Filter by budget range
- View cost breakdowns
- Quick access to destination details

### 🌍 Destination Details (`app/destination-details.tsx`)
- Beautiful hero image with gradient
- Cost breakdown visualization
- **Hotels Tab**: View accommodation options with prices
- **Transport Tab**: Flight and local transport options
- **Groups Tab**: Join travel groups for this destination
- **Save Trip**: Bookmark destinations to your profile

### 👥 Travel Groups (`app/group-details.tsx`)
- View group information
- See members and their roles
- **Join Group**: Instantly join travel groups (no approval needed)
- View trip dates and description
- Member avatars and count

### 📸 Community Feed (`app/(tabs)/community.tsx`)
- Instagram-style social feed
- Post photos from your trips
- Like and unlike posts (with pink heart animation)
- Comment on posts
- Username display for all posts
- Real-time updates
- Image upload from camera or gallery

### 👤 Profile (`app/(tabs)/profile.tsx`)
- **Posts Tab**: View your community posts
- **Saved Trips Tab**: See all saved destinations with images
- **My Groups Tab**: View groups you've joined
- Delete saved trips
- Username display

## 🎨 Design System

### Color Palette (`constants/theme.ts`)
```typescript
Primary:         #6C5CE7 (Purple)
Secondary:       #A29BFE (Light Purple)
Background:      #F5F5F5 (Light Gray)
Surface:         #FFFFFF (White)
Text Primary:    #1A1A1A (Near Black) - High Contrast
Text Secondary:  #666666 (Medium Gray)
Text Tertiary:   #999999 (Light Gray)
Liked Heart:     #E91E63 (Pink)
Success:         #4CAF50 (Green)
Error:           #B00020 (Red)
```

### Typography
- **Headings**: Bold, #1A1A1A, 18-24px
- **Body Text**: Bold, #1A1A1A, 15-16px
- **Captions**: #666666, 13-14px
- All text uses high contrast for visibility

### UI Components (React Native Paper)
- **Cards**: Elevated mode with white surface
- **Buttons**: Contained (primary) and Outlined modes
- **Chips**: Outlined mode for tags
- **TextInputs**: Outlined mode with labels
- **Icons**: Material icons via @expo/vector-icons
- **Images**: expo-image with caching
- **FABs**: Floating action buttons for primary actions

## 📂 Project Structure

```
TripWise/
├── app/                          # Expo Router file-based routing
│   ├── _layout.tsx              # Root layout with navigation
│   ├── modal.tsx                # Modal screen
│   ├── auth.tsx                 # Login/Signup screen
│   ├── suggestions.tsx          # Destination suggestions
│   ├── destination-details.tsx  # Destination info with tabs
│   ├── group-details.tsx        # Group information
│   └── (tabs)/                  # Tab navigator
│       ├── _layout.tsx          # Tab layout configuration
│       ├── index.tsx            # Home (Budget input)
│       ├── explore.tsx          # Browse destinations
│       ├── community.tsx        # Social feed
│       └── profile.tsx          # User profile
│
├── components/                   # Reusable components
│   ├── ui/
│   │   ├── collapsible.tsx      # Expandable sections
│   │   ├── group-card.tsx       # Travel group cards
│   │   └── icon-symbol.tsx      # Custom icons
│   ├── external-link.tsx
│   ├── haptic-tab.tsx          # Tab with haptic feedback
│   ├── hello-wave.tsx
│   ├── parallax-scroll-view.tsx
│   ├── themed-text.tsx         # Themed text components
│   └── themed-view.tsx         # Themed view components
│
├── constants/
│   └── theme.ts                 # App-wide theme configuration
│
├── lib/
│   └── supabase.ts             # Supabase client & helper functions
│
├── hooks/                       # Custom React hooks
│   ├── use-color-scheme.ts
│   ├── use-color-scheme.web.ts
│   └── use-theme-color.ts
│
├── assets/                      # Static assets
│   └── images/                 # App images
│
├── scripts/
│   └── reset-project.js        # Project reset utility
│
├── RESET_DATABASE.sql          # Complete database setup
├── ADD_SAMPLE_GROUPS.sql       # Sample data for testing
├── package.json
├── tsconfig.json
├── eslint.config.js
└── README.md
```

## 🗄️ Database Schema

### Core Tables

#### `user_profiles`
```sql
id              UUID PRIMARY KEY (references auth.users)
username        TEXT UNIQUE NOT NULL
full_name       TEXT
email           TEXT UNIQUE NOT NULL
bio             TEXT
avatar_url      TEXT
created_at      TIMESTAMP
updated_at      TIMESTAMP
```

#### `travel_groups`
```sql
id              UUID PRIMARY KEY
name            TEXT NOT NULL
description     TEXT
destination     TEXT
start_date      DATE
end_date        DATE
image_url       TEXT
created_by      UUID (references user_profiles)
created_at      TIMESTAMP
updated_at      TIMESTAMP
```

#### `group_members`
```sql
id              UUID PRIMARY KEY
group_id        UUID (references travel_groups)
user_id         UUID (references user_profiles)
role            TEXT ('admin' | 'member')
status          TEXT ('active' | 'inactive' | 'pending')
joined_at       TIMESTAMP
```

#### `community_posts`
```sql
id              UUID PRIMARY KEY
user_id         UUID (references user_profiles)
caption         TEXT
image_url       TEXT
location        TEXT
likes_count     INTEGER DEFAULT 0
comments_count  INTEGER DEFAULT 0
created_at      TIMESTAMP
```

#### `post_likes`
```sql
id              UUID PRIMARY KEY
post_id         UUID (references community_posts)
user_id         UUID (references user_profiles)
created_at      TIMESTAMP
UNIQUE(post_id, user_id)
```

#### `post_comments`
```sql
id              UUID PRIMARY KEY
post_id         UUID (references community_posts)
user_id         UUID (references user_profiles)
comment_text    TEXT NOT NULL
created_at      TIMESTAMP
```

#### `saved_trips`
```sql
id              UUID PRIMARY KEY
user_id         UUID (references user_profiles)
destination     TEXT
description     TEXT
image_url       TEXT
created_at      TIMESTAMP
```

#### `group_messages`
```sql
id              UUID PRIMARY KEY
group_id        UUID (references travel_groups)
user_id         UUID (references user_profiles)
message         TEXT NOT NULL
created_at      TIMESTAMP
```

### Row Level Security (RLS)

All tables have RLS policies enabled:

- **user_profiles**: Users can read all profiles, insert/update their own
- **travel_groups**: Anyone can read, authenticated users can create
- **group_members**: Anyone can read, members can manage their membership
- **community_posts**: Anyone can read, authenticated users can create/edit/delete their own
- **post_likes**: Anyone can read, users can like/unlike posts
- **post_comments**: Anyone can read, users can comment
- **saved_trips**: Users can only access their own saved trips
- **group_messages**: Only group members can read and send messages

### Storage Buckets

#### `post-images`
- Public bucket for community post images
- Anyone can view
- Authenticated users can upload
- Users can update/delete their own images

## 🔐 Authentication & Security

### Authentication Flow
1. **Sign Up**: Email, username, and password
2. **Profile Creation**: Automatic user profile creation via database trigger
3. **Login**: Email and username
4. **Session Management**: Persistent sessions with AsyncStorage
5. **Auto-login**: Remember me functionality

### Security Features
- **Row Level Security (RLS)**: All tables protected with RLS policies
- **Supabase Auth**: Secure authentication backend
- **Password Hashing**: Automatic by Supabase
- **Foreign Key Constraints**: Data integrity maintained
- **Unique Constraints**: Username and email uniqueness enforced

## � Real-time Features

### Supabase Realtime Integration
- **Community Posts**: Real-time updates when new posts are created
- **Likes & Comments**: Instant counter updates
- **Group Members**: Live member count updates
- **Optimistic UI**: Immediate feedback before server confirmation

### Database Triggers
- **Auto-update likes_count**: Triggers on post_likes INSERT/DELETE
- **Auto-update comments_count**: Triggers on post_comments INSERT/DELETE
- **Auto-update timestamps**: updated_at column on record changes

## � Key Technical Details

### Helper Functions (`lib/supabase.ts`)

The app includes comprehensive database helper functions:

```typescript
// Authentication
- getCurrentUser()           // Get current logged-in user
- signUp(email, password)    // Create new account
- signIn(email, password)    // Login
- signOut()                  // Logout

// Community
- getCommunityPosts()        // Fetch all posts with user info
- createPost(userId, caption, imageUrl, location)
- likePost(postId, userId)
- unlikePost(postId, userId)
- addComment(postId, userId, text)

// Groups
- getGroupsForDestination(destination)  // Get groups by location
- getGroupById(groupId)                 // Get group details
- getUserGroups(userId)                 // Get user's groups
- joinGroup(groupId, userId)            // Join a group (instant)

// Saved Trips
- saveTrip(userId, destination, description, imageUrl)
- getSavedTrips(userId)
- removeSavedTrip(tripId)
```

### Image Upload Flow

1. User selects image from gallery/camera
2. Image converted to FormData
3. Uploaded to Supabase Storage (post-images bucket)
4. Public URL returned
5. URL saved in database with post

### State Management

- **Local State**: useState for component-level state
- **Persistent Storage**: AsyncStorage for username and session
- **Server State**: Supabase real-time subscriptions
- **Optimistic Updates**: UI updates immediately, syncs with server

## 🐛 Troubleshooting

### Common Issues

#### "Invalid UUID" error when joining groups
- **Cause**: Using mock data instead of real database groups
- **Solution**: Run `ADD_SAMPLE_GROUPS.sql` in Supabase SQL Editor

#### Images not loading in Community feed
- **Cause**: Image URLs not accessible or storage bucket not public
- **Solution**: Check Supabase Storage policies, ensure bucket is public

#### Can't see saved trips
- **Cause**: Not logged in or RLS policy blocking access
- **Solution**: Ensure you're logged in, check RLS policies

#### Groups showing "Loading..." forever
- **Cause**: Database query failing, check console logs
- **Solution**: Check Supabase connection, verify tables exist

### Debug Console Logs

The app includes detailed console logging:
```
=== Loading groups for destination: Goa
Groups query result: { data: [...], error: null }
=== Starting save trip ===
Current user: [UUID]
Save result: { data: null, error: null }
```

## 🚧 Future Roadmap

### Planned Features
- [ ] **Group Chat**: Real-time messaging between group members
- [ ] **Itinerary Builder**: Day-by-day trip planning
- [ ] **Expense Splitting**: Track and split costs with group
- [ ] **Advanced Filters**: Filter by dates, categories, ratings
- [ ] **AI Recommendations**: Personalized suggestions
- [ ] **Push Notifications**: Group updates and messages
- [ ] **Multi-language**: Support for multiple languages
- [ ] **Dark Mode**: Theme switcher
- [ ] **Profile Editing**: Update bio, avatar, username
- [ ] **Search Functionality**: Search destinations and users
- [ ] **Map Integration**: View destinations on map
- [ ] **Weather Integration**: Show weather forecasts
- [ ] **Booking Integration**: Direct hotel/flight booking

### Technical Improvements
- [ ] Offline support with local caching
- [ ] Image optimization and lazy loading
- [ ] Performance monitoring
- [ ] Analytics integration
- [ ] Error tracking (Sentry)
- [ ] E2E testing
- [ ] CI/CD pipeline

## 📊 Performance Considerations

### Optimizations Implemented
- **Image Caching**: expo-image with built-in caching
- **Lazy Loading**: Components render on demand
- **Optimistic Updates**: UI updates before server response
- **Query Optimization**: Database queries with proper indexes
- **RLS Policies**: Efficient row-level security without recursion

### Best Practices
- TypeScript for type safety
- Modular component architecture
- Reusable helper functions
- Consistent error handling
- Console logging for debugging

## 🧪 Testing

### Manual Testing Checklist

**Authentication**
- [ ] Sign up with new email and username
- [ ] Login with existing account
- [ ] Logout and auto-login works
- [ ] Username displays correctly

**Community Feed**
- [ ] View all posts
- [ ] Create new post with image
- [ ] Like/unlike posts (pink heart animation)
- [ ] Add comments
- [ ] See real usernames

**Groups**
- [ ] View groups for a destination
- [ ] Join a group instantly
- [ ] See group in "My Groups" tab
- [ ] View group members

**Saved Trips**
- [ ] Save a destination
- [ ] View in Profile > Saved Trips
- [ ] Remove saved trip
- [ ] Images display correctly

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes**
   - Follow existing code style
   - Add comments for complex logic
   - Update README if needed
4. **Commit your changes**
   ```bash
   git commit -m "Add amazing feature"
   ```
5. **Push to your branch**
   ```bash
   git push origin feature/amazing-feature
   ```
6. **Open a Pull Request**

### Development Guidelines
- Use TypeScript for type safety
- Follow React Native best practices
- Use React Native Paper components
- Add console.log for debugging (remove in production)
- Test on both iOS and Android if possible
- Update documentation for new features

## 📄 License

MIT License - feel free to use this project for learning or building your own app!

## 🙏 Acknowledgments

- **Expo Team**: For the amazing React Native framework
- **Supabase Team**: For the incredible backend platform
- **React Native Paper**: For beautiful Material Design components
- **Community**: For inspiration and support

## 📞 Support & Contact

### Need Help?

1. **Check Documentation**: Read this README thoroughly
2. **Check Console Logs**: Most issues show errors in console
3. **Database Issues**: Verify SQL scripts ran successfully
4. **Supabase Dashboard**: Check tables, policies, and storage

### Useful Resources
- [Expo Documentation](https://docs.expo.dev/)
- [React Native Paper](https://callstack.github.io/react-native-paper/)
- [Supabase Documentation](https://supabase.com/docs)
- [React Native](https://reactnative.dev/)

---

<div align="center">
  <h3>🌍 Made with ❤️ for travelers worldwide</h3>
  <p>Happy travels! ✈️</p>
</div>
