# KidsTube
Lightweight Kotlin WebView wrapper to run YouTube Kids on Amazon Fire OS without Google Play Services.
# KidsTube

A simple Kotlin WebView app I made so YouTube Kids works on an Amazon Fire tablet without having to install Google Play Services.

## Why I made it
Fire tablets don't have Google Play Services out of the box, and Amazon Kids profiles block normal web browsers. I threw this together to wrap the YouTube Kids site into a regular Android APK so I could sideload it onto the parent profile and share it straight to a kid's profile.

## What it does
- Runs YouTube Kids: Loads youtubekids.com as a tablet browser with JavaScript, cookies, and login sessions enabled.
- Full-screen video: Supports full-screen playback properly instead of breaking or shrinking the video.
- Keeps links inside the app: Blocks random external links so kids stay on YouTube Kids.
- Back button works right: Pressing the tablet's Back button goes to the previous page instead of closing the app.

## Built with
- Kotlin
- Android Studio (Minimum SDK 28 / Fire OS 8)

## How to install on a Fire tablet
1. Build the APK in Android Studio (Build > Generate App Bundles or APKs > Generate APKs).
2. Turn on Apps from Unknown Sources in the Fire tablet's settings on the parent profile.
3. Install the APK from the Files app.
4. Go to Settings > Profiles & Family Library, pick the kid's profile, and share KidsTube under Games & Apps.
