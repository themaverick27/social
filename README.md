# Social App

A fully responsive Instagram-style social media app built with Flutter — works across Android, iOS, and Web. Real-time posts, likes, comments, follows, and more, powered by Firebase.

## Features

- Responsive UI across Android, iOS, and Web
- Email & password authentication
- Create posts with images and captions
- Real-time feed of posts
- Like & comment on posts
- Search users
- Follow / unfollow users
- View user profiles, followers, and following lists
- Real-time data sync via Firestore
- Sign out

## Tech Stack

- **Client:** Flutter, Provider (state management)
- **Backend:** Firebase Authentication, Cloud Firestore, Firebase Storage

## Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev) installed and configured (`flutter doctor` should pass)
- A [Firebase](https://firebase.google.com) account
- [Node.js](https://nodejs.org) (required for Firebase CLI)
- Firebase CLI: `npm install -g firebase-tools`
- FlutterFire CLI: `dart pub global activate flutterfire_cli`

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/social_app.git
   cd social_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Create a Firebase project**
   - Go to the [Firebase Console](https://console.firebase.google.com/)
   - Create a new project

4. **Connect Firebase to the app**
   ```bash
   firebase login
   flutterfire configure
   ```
   This generates `lib/firebase_options.dart` with your project's config and registers your app on the selected platforms.

5. **Enable Firebase services** (in the Firebase Console)
   - **Authentication** → enable Email/Password sign-in
   - **Firestore Database** → create database
   - **Storage** → enable storage bucket

6. **Run the app**
   ```bash
   flutter run                 # Android/iOS device or emulator
   flutter run -d chrome       # Web
   ```

## Project Structure

```
lib/
├── models/         # Data models (User, Post, etc.)
├── providers/       # State management (Provider)
├── resources/        # Firebase interaction logic (auth, firestore methods)
├── responsive/       # Responsive layout widgets (mobile/web)
├── screens/          # App screens (login, feed, profile, etc.)
├── utils/            # Utility functions and constants
├── widgets/           # Reusable UI components
└── main.dart          # App entry point
```

## Contact

If you’d like to connect or collaborate, reach out via [LinkedIn](https://www.linkedin.com/in/aniweshkumar27/).

---