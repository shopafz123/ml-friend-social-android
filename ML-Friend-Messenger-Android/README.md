# ML Friend Messenger Android project

Open this folder in Android Studio (Giraffe or newer), allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Setup
- Install and activate ML Friend WordPress plugin version 2.8.8 on the site.
- Ensure the site uses HTTPS and REST API is reachable. The app requires Android 7.0 (API 24) or newer.
- Launch the app, enter the full site URL, then use an existing non-administrator ML Friend member account.

## Important
This is the Android Studio source project, not a compiled APK. A working APK must be built and tested with Android SDK/Gradle on a build machine. The current environment does not have Android SDK or Gradle installed.
The first version supports login plus its core screen (feed or one-to-one text chat). Push notifications, media messaging, group chat, background sync, and production security review remain future work.


        ## Cloud APK build (GitHub Actions)
        1. Create a new GitHub repository and upload the contents of this project folder.
        2. Open the repository's **Actions** tab.
        3. Run **Build Android APK** (or push to main/master).
        4. When the workflow finishes, open its run and download the APK from **Artifacts**.
        This creates a debug APK for testing, not a Play Store release-signed APK.
        
Plugin dependency: install ML Friend WordPress Plugin v2.8.9 or newer. Both apps use independent login tokens, so both can remain signed in at the same time.
