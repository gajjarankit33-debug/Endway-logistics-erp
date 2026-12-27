ENDWAY LOGISTICS ERP — PWA DEPLOYMENT PACKAGE

Files:
- index.html: Existing Endway ERP page with PWA registration and update prompt.
- manifest.webmanifest: Installable app settings.
- sw.js: Service worker for app shell and update activation.
- icon-192.png / icon-512.png: App icons made from the logo image supplied in chat.

IMPORTANT:
1. Upload ALL files in this folder to the ROOT of an HTTPS static hosting site.
2. Do not rename index.html, sw.js, manifest.webmanifest, or the icon files.
3. Open the hosted HTTPS URL in Chrome/Edge.
4. Android: browser menu > Install app / Add to Home screen.
5. Desktop: use the install icon in the browser address bar (if offered).
6. iPhone/iPad: Safari Share > Add to Home Screen.

UPDATES:
When a newer version is uploaded to the same hosting location, the service worker can detect it and show the "Update કરો" prompt. Users tap Update to reload the new version.

LIMITATION:
This package is ready for hosting, but it is not publicly hosted yet. A public HTTPS URL is required before it can be installed on multiple devices. Cloud data sync must be separately verified; PWA packaging alone does not create database sync.
