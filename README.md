# Campus Connect

A mobile social media application designed for college students.

## Features

- User Authentication (Registration + Login using Firebase Authentication)
- Profile Setup/Edit with profile photo, name, and bio
- Post Creation with text and images
- Like & Comment on posts
- Search users to find friends
- Logout functionality

## Tech Stack

- Flutter + Dart (Frontend)
- Firebase Authentication (User Authentication)
- Cloud Firestore (Database)
- Firebase Storage (Image Storage)

## Setup Instructions

1. Clone the repository
2. Run `flutter pub get` to install dependencies
3. Create a Firebase project at https://console.firebase.google.com/
4. Add your Android and iOS apps to the Firebase project
5. Download the `google-services.json` (Android) and `GoogleService-Info.plist` (iOS) files
6. Place `google-services.json` in `android/app/` directory
7. Place `GoogleService-Info.plist` in `ios/Runner/` directory
8. Run `flutterfire configure` to generate Firebase options
9. Uncomment the Firebase initialization code in `lib/main.dart`
10. Run the app with `flutter run`

## Folder Structure

```
lib/
├── main.dart
├── models/
│   ├── user_model.dart
│   └── post_model.dart
├── screens/
│   ├── splash_screen.dart
│   ├── login_screen.dart
│   ├── signup_screen.dart
│   ├── home_screen.dart
│   ├── profile_screen.dart
│   ├── edit_profile_screen.dart
│   ├── create_post_screen.dart
│   └── search_screen.dart
├── services/
│   ├── auth_service.dart
│   ├── database_service.dart
│   └── storage_service.dart
└── firebase_options.dart
```

## Dependencies

- firebase_core: Firebase Core SDK
- firebase_auth: Firebase Authentication
- cloud_firestore: Cloud Firestore Database
- firebase_storage: Firebase Storage
- image_picker: For selecting images from device