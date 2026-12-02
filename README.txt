STUDY KARO — PWA FILES

Included:
- index.html: your uploaded website with PWA metadata, service-worker registration, and an install button.
- manifest.json: app name, icon, display and launch settings.
- service-worker.js: basic offline shell caching.
- icons/: generated Study Karo app icons.

PUBLISH:
1. Upload these files/folders to the ROOT of your existing GitHub repository.
2. Keep index.html at the same level as manifest.json and service-worker.js.
3. Keep icons folder and both PNG icons.
4. Commit/push changes and open:
   https://gaurav-designs.github.io/GK-Academy-/
5. In Chrome Android, open the site and use the Install Study Karo button, or Chrome menu > Install app.

APK:
After publishing and confirming the PWA works, open https://www.pwabuilder.com/
Enter https://gaurav-designs.github.io/GK-Academy-/ and follow the Android package steps.
APK signing / package configuration is completed in PWABuilder. Do not change the site URL or package ID after setting up Android Digital Asset Links.
Note: service worker caches the app shell only; external platforms/videos still require internet.
