LEASE CALCULATOR - ANDROID PROJECT (Capacitor)
1. Create a free account at github.com, make a new PRIVATE repository.
2. Upload ALL files of this folder (including the hidden .github folder) to it.
3. Open the repo > Actions tab > "Build Android APK and AAB" > Run workflow.
4. After ~5-8 minutes, open the finished run and download the "android-build" file at the bottom.
   It contains lease-calculator.apk (install on phones) and, once you add signing secrets, the .aab for Play Store.
Before Play Store: change "appId" in capacitor.config.json to your own unique id (e.g. com.yourname.leasecalc).
