MY EXPENSE TRACKER — FIRST PWA VERSION

Files:
- index.html: app UI and transaction logic
- manifest.webmanifest: installable PWA metadata
- sw.js: offline cache
- icon.svg: app icon

Features:
- Monthly income, expenses, and balance
- Add income and expenses with category, note, and date
- History with edit/delete
- Category-wise monthly spending report
- JSON backup and restore
- Local browser storage (localStorage)
- Service worker offline cache

IMPORTANT:
1. PWA installation and offline service worker require HTTPS hosting (or localhost).
2. Upload all files together to a static HTTPS host such as GitHub Pages or Netlify.
3. Open the HTTPS site in Android Chrome, then use browser menu > Install app / Add to Home screen.
4. Data stays in that browser on that device. It does not sync between devices.
5. Export a JSON backup regularly. Clearing browser site data may erase transactions.

This is a starter version. Test it with sample entries and take a backup before relying on it.
