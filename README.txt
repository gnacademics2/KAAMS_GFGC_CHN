KAAMS LEAVE & TOUR REGISTER — INSTALLABLE APP SETUP
Government First Grade College, Chamarajanagar
=====================================================

This folder turns the register into an installable app (a "PWA") for
Windows/Mac desktops and Android phones — an icon on your desktop/home
screen, opens in its own window without browser tabs or address bar, and
works offline once loaded.

IMPORTANT — WHY HOSTING IS NEEDED
----------------------------------
Browsers only allow "Install app" / "Add to Home Screen" for pages served
over a real web address (http:// or https://), not for a file opened
directly by double-clicking (file://). So this folder needs to be put
on a small web server first. Three easy ways to do that, easiest first:

OPTION A — One college computer only (5 minutes, no internet needed)
----------------------------------------------------------------------
1. Copy this whole folder onto the computer.
2. Install Python if not already present (most Windows/Mac machines have
   it, or get it free from python.org).
3. Open a terminal / command prompt INSIDE this folder and run:
       python3 -m http.server 8000
   (On Windows it may just be "python -m http.server 8000")
4. Open Chrome or Edge and go to:  http://localhost:8000
5. You'll see an install icon (⊕) in the address bar — click it, or use
   the browser menu → "Install KAAMS Leave & Tour Register".
6. Leave the terminal window running whenever you want the app to work;
   once installed, the app opens like a normal program from then on
   (it caches itself for offline use, so you won't need the server
   running every single time — but the very first install does).

OPTION B — Share it across the whole office over your LAN (Wi-Fi/network)
----------------------------------------------------------------------
1. Same as Option A, but on step 4, other computers/phones on the same
   Wi-Fi network can visit:  http://<that-computer's-IP-address>:8000
   (Find the IP address with "ipconfig" on Windows or "ifconfig" on Mac.)
2. On an Android phone, open that address in Chrome, then use Chrome's
   menu (⋮) → "Add to Home screen" / "Install app".

OPTION C — Free permanent hosting (recommended for long-term use)
----------------------------------------------------------------------
Use a free static hosting service so the address never changes and
nobody needs to keep a terminal open:
  - GitHub Pages: create a free GitHub account, create a new repository,
    upload all files in this folder, then enable Pages in the repo
    Settings. You'll get a permanent https:// address.
  - Netlify Drop (app.netlify.com/drop): drag this whole folder onto the
    page — it gives you a live https:// link in seconds, no account
    strictly required for a quick link.
Once hosted at an https:// address, open it in Chrome (desktop or
Android) and use "Install app" / "Add to Home screen" as above.

WHAT'S IN THIS FOLDER
----------------------
  index.html   — the app itself
  manifest.json — tells the browser the app's name, icon, and colors
  sw.js         — service worker; caches the app so it works offline
  icons/        — app icons used on the desktop/home screen

DATA STORAGE — READ THIS
--------------------------
Once this app is hosted on its own address (Options A/B/C above) and
opened outside the Claude.ai preview, it automatically switches to
saving your faculty, leave, and tour data in that browser's own local
storage on that device. This means:
  - Data stays on the device/browser where you use it. It does not
    sync between different computers or phones automatically.
  - Use the "⬇ Export CSV" buttons regularly to back up your registers,
    and keep the underlying files (this whole folder) backed up too.
  - If you clear that browser's site data/cookies, the saved records
    will be cleared as well — export important data before doing so.

VERIFYING ENTITLEMENTS
------------------------
Default leave-type entitlements (CL 15, EL 30, HPL 20, etc.) in this
app are indicative placeholders only. Please verify actual quotas with
your HR office or the latest DCE circular and correct them in the
"Leave & Tour Types" and "Leave Balances" tabs before relying on the
app for official records.
