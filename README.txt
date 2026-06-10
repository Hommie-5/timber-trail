TIMBER TRAIL - how to make it a real app on your phone
=======================================================

WHAT THIS IS
A Progressive Web App (PWA): host these files on any HTTPS site,
open the link on a phone, add it to the home screen - you get a
fullscreen app with an icon that works offline.

FILES
  index.html            the whole game (self-contained)
  manifest.webmanifest  app name, icon, fullscreen mode
  sw.js                 service worker - makes it work offline
  icon-*.png            app icons (Arseniy approves)

EASIEST HOSTING: GITHUB PAGES (free, ~5 minutes)
1. Create a free account at github.com if you don't have one.
2. Click "+" (top right) -> New repository. Name it e.g. timber-trail.
   Make it Public. Create.
3. On the repo page: "uploading an existing file" -> drag ALL files
   from this folder -> Commit changes.
4. Repo Settings -> Pages -> Source: "Deploy from a branch",
   Branch: main, folder: / (root) -> Save.
5. Wait ~1 minute. Your game is live at:
   https://YOUR_USERNAME.github.io/timber-trail/

ALTERNATIVE: NETLIFY (even faster)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page. Done - you get a link.

INSTALL ON IPHONE
1. Open the link in Safari.
2. Share button -> "Add to Home Screen" -> Add.
3. Launch from the icon: fullscreen, no browser bars, works offline.

INSTALL ON ANDROID
1. Open the link in Chrome.
2. Menu (three dots) -> "Add to Home screen" / "Install app".

WANT A REAL APP STORE APP LATER?
The same game can be wrapped with Capacitor (capacitorjs.com) into a
native iOS/Android app. Requires a Mac with Xcode and an Apple
Developer account ($99/year) for iOS. The game code stays the same.
