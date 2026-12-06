NutriSnap: build the APK
Create a new GitHub repo and upload everything in this folder (keep the .github folder).
Open the repo's Actions tab. The "Build APK" workflow runs on its own (or press Run workflow).
When it finishes (about 5 minutes), open the run and download the NutriSnap-apk artifact. Unzip it to get app-debug.apk.
Copy the APK to your Android phone and open it. Allow "install unknown apps" when asked.
In the app, tap API key and paste your Anthropic API key so meal scanning works.
Prefer a local build? Install Node 20, JDK 17 and Android Studio, then run:
npm install && npx cap add android && npx cap sync android && npx cap open android
Add  to android/app/src/main/AndroidManifest.xml first.