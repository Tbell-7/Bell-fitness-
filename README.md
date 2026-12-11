# Bell Fitness

A mobile-friendly Progressive Web App for the Bell Fitness seven-day dumbbell + bench + bodyweight training plan.

## Included
- Original seven-day workout split (including Thursday active recovery and Sunday conditioning)
- Exercise completion, set/rep and dumbbell load logging
- 45-minute timer
- Body-weight log and goal tracker
- 8-week progression guide
- Local browser storage and offline caching after first visit

## Publish it so you can add it to your iPhone Home Screen
The app must be hosted at an HTTPS web address. One simple option is GitHub Pages:

1. Create or sign in to a GitHub account.
2. Create a new public repository named `bell-fitness`.
3. Upload all four app files from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Your address will look like `https://YOUR-USERNAME.github.io/bell-fitness/`.
7. On your iPhone, open that address in Safari, tap **Share → Add to Home Screen**, make sure **Open as Web App** is enabled if shown, then tap **Add**.

Important: The address above is a pattern, not a live published link. You must publish the files to obtain your actual URL. Workout and weigh-in logs are stored in that browser on that device; clearing Safari website data can erase them. This package does not upload data to a server.
