# SlideAnim Studio Pro v3 — Android/PWA

## Browser se install
1. `SlideAnim-App` folder ko HTTPS hosting par upload karein.
2. Android Chrome mein link open karein.
3. Neeche **“SlideAnim ko Android app ki tarah install karein”** button dabayein.
4. Ya Chrome menu **Add to Home screen / Install app** select karein.

## Same phone par preview
1. Computer aur phone ko same Wi-Fi par rakhein.
2. Computer par project folder serve karein:
   `python3 -m http.server 4173`
3. Chrome se computer ka LAN IP aur port open karein:
   `http://<computer-ip>:4173`
4. Manifest install ke liye HTTPS preferred hai.

## Included
- Standalone PWA manifest and icons
- Service worker/offline app shell
- Local Tailwind CSS
- Local PDF.js assets
- Android Capacitor project wrapper

## APK build status
Native wrapper `android/` mein hai, lekin current environment mein Google Android Maven host DNS unavailable tha. HTTPS-hosted PWA install aur Android wrapper source dono included hain.
