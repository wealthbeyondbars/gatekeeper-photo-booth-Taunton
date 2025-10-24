Gatekeeper Photo Booth (No-App Web Camera)
===============================================

What this is
------------
A simple, no-dependency webpage that opens the phone's camera, places your transparent overlay on top, and lets users snap & download a photo.

How to use
----------
1) Host these files on any static host (Netlify, Vercel, GitHub Pages, your own website).
2) Open the page over HTTPS (required for camera access).
3) Print a QR code pointing to your hosted URL (use Canva's QR tool or any QR generator).
4) On the phone, allow camera access. Tap "Snap & Download" to save the image.

Files
-----
- index.html            The entire app
- assets/gatekeeper_overlay.png   Your transparent overlay

Notes
-----
- For best results, design the overlay at 1080x1920 with transparency (already included).
- Use the "Flip camera" link to switch between front/back cameras.
- iOS Safari may save to Photos or Files depending on device settings.
