# Lịch trình Đà Lạt 2026

Mobile-first live itinerary for Slimcase Team Retreat 2026 (Đà Lạt, 17–20/12/2026): now/next countdown,
day-by-day schedule and Google Maps directions. Static site for GitHub Pages; works offline after the
first visit (service worker) and can be added to the home screen.

- `index.html`: the whole app (itinerary data is inline)
- `fonts.css`: Be Vietnam Pro embedded, so no external requests
- `sw.js`: offline cache. **Bump `VERSION` whenever any file changes**, so phones fetch the new copy
- `manifest.webmanifest`, `icon*`: home-screen app

Source: Google Sheet "Timeline - 3N2Đ - ĐÀ LẠT (Dự kiến)", tab "Lịch trình". Times are Vietnam time (GMT+7).
