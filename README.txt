# Sudip's Daily Routine PWA

## What's included
- Weekly timetable transcribed from your screenshot (Mon-Sun).
- Daily checkboxes saved in this browser/device using localStorage.
- Separate completion state for each calendar date.
- Add custom tasks, edit/delete custom tasks, reset a day's checkmarks.
- Export/import JSON backup.
- Offline cache after first successful visit.
- Installable Android PWA (requires HTTPS hosting).

## Publish it for Android
1. Extract this ZIP.
2. Upload the contents of this folder to a static HTTPS host, such as GitHub Pages or Netlify.
   Keep `index.html`, `manifest.webmanifest`, `sw.js`, and icon files together at the site root.
3. Open the published HTTPS URL in Chrome on your Android phone.
4. Open Chrome ⋮ and choose **Install app** or **Add to Home screen**.
5. Launch it from the new home-screen icon.

## Important
- A PWA cannot be installed directly from a ZIP or a `file://` URL; it must be served from HTTPS (localhost is for development).
- Checkmarks and custom tasks are stored locally in the browser on this device. Clearing browser/site data can erase them. Use **Export backup** periodically.
- Each calendar date has its own checklist state. Nothing is erased at midnight; the new date starts unchecked.
- Slots marked `X` in your timetable are treated as free/rest periods and are not shown as tasks.
