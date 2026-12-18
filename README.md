# clusterlevelmockgunotsavtengahollacrc
A page to view and download Gunotsav Grade Card
Cluster Level Mock Gunotsav Result Portal — Installable Mobile App (PWA)
Tengaholla Cluster, South Block, Sarupathar (Golaghat)

FILES INCLUDED:
- index.html      : Main portal app (CRCC Admin + School Login + Attendance)
- manifest.json   : App name, theme color & icon configuration
- sw.js           : Service worker for offline app shell & installability
- icon-192.png    : Home screen icon (192x192)
- icon-512.png    : Splash/App icon (512x512)

HOW TO PUBLISH & INSTALL AS A FREE APP (NO PLAY STORE FEE):
1. Unzip this folder.
2. Go to https://app.netlify.com/drop (free) or GitHub Pages and upload the entire folder.
   You will get a free HTTPS link (e.g. https://tengaholla-gunotsav.netlify.app).
3. Open that link on any Android phone (Chrome), iPhone (Safari), or PC (Chrome/Edge):
   - Android Chrome: Tap Menu (⋮) -> "Install app" or "Add to Home screen"
   - iPhone Safari : Tap Share -> "Add to Home Screen"
   It installs with the app icon and opens full-screen like a native app.

IMPORTANT NOTE FOR MULTI-DEVICE DATA SHARING:
Right now this app stores uploaded Grade Cards and Attendance inside each device's browser storage (IndexedDB).
To make CRCC uploads and School attendance submissions sync online across different phones/computers, connect a free Firebase (Firestore + Storage) or Supabase backend.
