# Holiday Home

A React Native / Expo mobile application for discovering and booking holiday homes. This Airbnb-style app allows users to explore listings, view properties on a map, and manage bookings.

## 📱 Project Overview

**Holiday Home** is a cross-platform mobile application built with Expo and React Native. It features:

- **Explore Listings**: Browse holiday homes by category (Tiny homes, Cabins, Trending, Play, City, Beachfront, Countryside)
- **Map View**: Visualize listings on an interactive map with clustering
- **Property Details**: View detailed information, photos, host info, and amenities
- **User Authentication**: Google & Facebook OAuth via Clerk
- **Booking System**: Reserve properties (connects to a backend API)
- **Profile Management**: View user profile and saved reservations

---

## 🏗️ Architecture & Folder Structure

```
Holiday-Home/
├── app/                          # Expo Router file-based routing
│   ├── _layout.tsx               # Root layout with auth, fonts, splash
│   ├── (tabs)/                   # Tab navigation group
│   │   ├── _layout.tsx           # Tab bar configuration
│   │   ├── index.tsx             # Explore screen (list view)
│   │   ├── trips.tsx             # Map view screen
│   │   └── profile.tsx           # User profile screen
│   ├── (modals)/                 # Modal navigation group
│   │   ├── login.tsx             # OAuth login screen
│   │   └── booking.tsx           # Booking confirmation modal
│   └── listing/
│       └── [id].tsx              # Dynamic property detail screen
├── components/                   # Reusable UI components
│   ├── ExploreHeader.tsx         # Category filter header with scroll
│   ├── Listings.tsx              # FlatList of property cards
│   └── ListingsMap.tsx           # MapView with clustering markers
├── constants/
│   ├── Colors.ts                 # App color palette
│   └── Styles.ts                 # Shared StyleSheet styles
├── hooks/
│   └── useWarmUpBrowser.ts       # WebBrowser warm-up hook for OAuth
├── interfaces/
│   └── linsing.ts                # TypeScript interfaces for listings
├── assets/
│   ├── images/                   # App icons, splash, logos
│   ├── fonts/                    # Montserrat font family
│   └── data/                     # Static JSON listing data
├── app.json                      # Expo configuration
├── babel.config.js               # Babel presets & plugins
├── metro.config.js               # Metro bundler config
├── tsconfig.json                 # TypeScript configuration
├── package.json                  # Dependencies & scripts
└── .env                          # Environment variables
```

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| **Framework** | Expo SDK 52, React Native 0.74.5 |
| **Routing** | Expo Router v4 (file-based) |
| **Navigation** | React Navigation 6, react-native-screens, react-native-safe-area-context |
| **Authentication** | Clerk (Google & Facebook OAuth) |
| **Animations** | React Native Reanimated 3 |
| **Maps** | react-native-maps, react-native-map-clustering |
| **Maps Provider** | Google Maps (PROVIDER_GOOGLE) |
| **Gesture Handling** | react-native-gesture-handler |
| **Fonts** | expo-font (Montserrat family) |
| **Secure Storage** | expo-secure-store |
| **Web Browser** | expo-web-browser (OAuth) |
| **Haptics** | expo-haptics |
| **State Management** | React hooks (useState, useEffect, useMemo) |
| **Language** | TypeScript |
| **Testing** | Jest with jest-expo |
| **Package Manager** | npm |

---

## 📦 Key Dependencies

### Core
- `expo@^52.0.0` - Expo SDK
- `react@18.2.0`, `react-native@0.74.5`
- `expo-router@~4.0.0` - File-based routing
- `@clerk/clerk-expo@^0.19.22` - Authentication

### UI & Navigation
- `@expo/vector-icons@^14.0.0` - Icon libraries (Ionicons, MaterialIcons, etc.)
- `@react-navigation/native@^6.1.6`
- `react-native-screens@~3.34.0`
- `react-native-safe-area-context@~4.10.0`
- `react-native-gesture-handler@~2.16.0`
- `react-native-reanimated@~3.6.0`

### Maps & Location
- `react-native-maps@1.7.1`
- `react-native-map-clustering@^3.4.2`

### Expo Modules
- `expo-font@~13.0.1`
- `expo-secure-store@~13.0.0`
- `expo-web-browser@~13.0.0`
- `expo-haptics@~13.0.0`
- `expo-splash-screen@~0.30.0`
- `expo-linking@~6.0.0`
- `expo-constants@~17.0.0`
- `expo-asset@~11.0.1`
- `expo-file-system@~18.0.0`
- `expo-keep-awake@~14.0.0`
- `expo-system-ui@~3.0.0`
- `expo-modules-core@~2.0.0`

### Dev Dependencies
- `babel-preset-expo@~12.0.0`
- `jest@^29.2.1`, `jest-expo@~52.0.0`
- `typescript@^5.1.3`

---

## 🔧 Prerequisites

Before you begin, ensure you have:

- **Node.js** v18+ (recommended: v20 LTS)
- **npm** v9+ (comes with Node.js)
- **Expo CLI** (`npm install -g expo-cli`)
- **Git** for version control
- **Android Studio** (for Android emulator) or **Xcode** (for iOS simulator, macOS only)
- **Google Maps API Key** (for map functionality)
- **Clerk Account** (for authentication)

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/M-E-U-E/Holiday-Home.git
cd Holiday-Home
```

### 2. Install Dependencies

```bash
npm install
```

> **Note**: If you encounter peer dependency issues, try:
> ```bash
> npm install --legacy-peer-deps
> ```

### 3. Configure Environment Variables

The `.env` file is already present with a test Clerk publishable key. For production, update with your own keys:

```bash
# .env
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_your_key_here
```

### 4. Configure Google Maps (Required for Map Screen)

**Android** (`android/app/src/main/AndroidManifest.xml`):
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_ANDROID_API_KEY"/>
```

**iOS** (`ios/YourApp/AppDelegate.mm`):
```objective-c
[GMSServices provideAPIKey:@"YOUR_IOS_API_KEY"];
```

**Web**: Add to `app.json` under `expo.web`:
```json
"web": {
  "config": {
    "googleMapsApiKey": "YOUR_WEB_API_KEY"
  }
}
```

---

## ▶️ How to Run

### Development Server

```bash
# Start Expo development server
npm start
# or
npx expo start
```

This opens the Expo Dev Tools in your browser. From there you can:

| Platform | Command | Shortcut |
|----------|---------|----------|
| **Web** | `npm run web` | `w` in terminal |
| **iOS Simulator** | `npm run ios` | `i` in terminal |
| **Android Emulator** | `npm run android` | `a` in terminal |
| **Physical Device** | Scan QR code with Expo Go app | — |

### Individual Platform Commands

```bash
# Web only
npm run web

# iOS (macOS only)
npm run ios

# Android
npm run android
```

### Run Tests

```bash
npm test
```

### TypeScript Check

```bash
npx tsc --noEmit
```

---

## ✅ Verification Checklist

After starting, verify:

1. **App loads** - No red screen errors
2. **Explore tab** - Shows categories and listings
3. **Category filtering** - Tap categories to filter listings
4. **Map tab** - Loads map with clustered markers (requires Google Maps API key)
5. **Listing detail** - Tap a listing to view details, images, host info
6. **Login modal** - "Continue with Google/Facebook" works (requires valid Clerk config)
7. **Profile tab** - Shows user info after login
8. **Reserve button** - Triggers API call to `http://10.0.2.2:3000/profile`

---

## 🔑 Key Features Explained

### Authentication Flow (Clerk)
- `app/_layout.tsx` wraps app in `<ClerkProvider>` with token cache using `expo-secure-store`
- Unauthenticated users redirected to `/(modals)/login`
- OAuth via `expo-web-browser` with Google & Facebook strategies

### Navigation Structure
```
Root Stack (app/_layout.tsx)
├── (tabs) - Bottom tabs
│   ├── index (Explore)
│   ├── trips (Map)
│   └── profile
├── (modals) - Modal presentations
│   ├── login
│   └── booking
└── listing/[id] - Dynamic detail screen
```

### Data Flow
- Static listing data in `assets/data/airbnb-listings.json` (GeoJSON also available)
- Listings filtered client-side by category
- Map uses GeoJSON format from `airbnb-listings.geo.json`
- Booking POSTs to `http://10.0.2.2:3000/profile` (local backend expected)

### Fonts
Custom Montserrat fonts loaded via `expo-font`:
- `mon` (Regular)
- `mon-sb` (SemiBold)
- `mon-b` (Bold)

---

## ⚠️ Common Errors & Troubleshooting

### "Module not found" / Metro cache issues
```bash
npx expo start -c
# or
rm -rf node_modules && npm install
```

### Google Maps not loading
- Verify API key is correctly configured for each platform
- Enable "Maps SDK for Android/iOS" in Google Cloud Console
- Check bundle identifier/package name matches API key restrictions

### Clerk OAuth fails
- Verify `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY` in `.env`
- Check Clerk Dashboard: allowed redirect origins include `myapp://` (from `app.json` scheme)
- Ensure `expo-web-browser` warm-up is called (see `useWarmUpBrowser.ts`)

### Android build fails
```bash
cd android && ./gradlew clean && cd ..
npx expo run:android
```

### iOS build fails (macOS)
```bash
cd ios && pod install && cd ..
npx expo run:ios
```

### Reanimated 3 errors
- Ensure `react-native-reanimated/plugin` is in `babel.config.js`
- Clear Metro cache: `npx expo start -c`

### "Network request failed" on booking
- Backend must be running at `http://10.0.2.2:3000` (Android emulator localhost)
- For iOS simulator: `http://localhost:3000`
- For physical device: use your machine's LAN IP

---

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start Expo dev server |
| `npm run android` | Run on Android emulator/device |
| `npm run ios` | Run on iOS simulator (macOS) |
| `npm run web` | Run in web browser |
| `npm test` | Run Jest tests in watch mode |

---

## 🔒 Security Notes

- **CVE-2026-124078 Fixed**: Upgraded to Expo 52 with `plist@^5.0.1` and `simple-plist@^1.4.0` via npm overrides/resolutions
- Clerk publishable key in `.env` (test key included)
- No secrets committed to repository

---

## 📄 License

Private project - not for distribution.

---

## 🤝 Contributing

This is a personal project. For questions or issues, please open a GitHub issue.

---

**Built with** ❤️ **using Expo, React Native, and Clerk**