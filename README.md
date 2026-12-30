# bus_tracking_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.


### Important Downloads
https://pub.dev/packages/flutter_launcher_icons#-installing-tab-

**Bus Tracking App:**
This app is flutter-based android application that allows users to track buses in real time using location data.
The app is integrated with Firebase for authentication and data storage, and it uses Google AI for maps and OAuth-based 
sign in.

**Features**
-Google sign-in with OAuth 2.0
-Real-time location tracking using Google Maps
-Cloud Firestore for storing bus and user data
-Push notifications
-Easy-to-use UI with Material Design
-Packaged as a native Android App

**TechStack**
-Frontend:Flutter
-Backend:Firebase
-Authentication:Google OAuth via Firebase Auth
-Maps and Tracking:Google mas SDK, Geolocation and Location permissions

**Installtion**
Prerequisites:
-Flutter SDK installed
-Android Studio with flutter extensions
-A firebase project(with Android App added)
-Google maps API key
-Google OAuth 2.0 credentials

**Install Dependencies**
flutter pub get

**Notes**
-Ensure location permissions our granted
-If location tracking doesn't work, check you Google API billing and keys
-You may need to configure SHA-1 keys for Google Sign-In in Firebase