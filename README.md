# Refboard

A reference board for interior design students. Keep every reference for a design project in one place: photos, Pinterest links, files, sizes, materials and prices.

**Try it:** https://izza521.github.io/Refboard-testing/

## What it does

- **Projects:** one project per design brief, each with its own animated cover scene or your own photo
- **Refs by category:** mood & inspiration, furniture, materials & finishes, lighting, plans & drawings, site & rooms, lecturer feedback
- **Quick add:** paste a photo or link, pick photos and files, or sketch, saved in a second
- **Measurements:** W × D × H in mm, cm, m, in or ft, with automatic conversion and floor area for rooms
- **Files:** attach PDFs, Word files, DWG, SketchUp and more
- **Draw on photos:** mark up any photo with arrows, circles and text
- **Search and filters:** by material, room, style, supplier or file name, and typos are fine
- **Mood boards:** arrange photos, colours, labels and sticky notes, then save as a picture or A3 PDF
- **Furniture & finishes schedule:** a priced FF&E table, downloadable as an Excel file with photos
- **Project PDF:** every ref, the mood board and the schedule in one file
- **Colour palettes:** pulled from each photo and from the whole project
- **Tidy score and badges:** a nudge to fill in the details
- **Cloud sync (optional):** sign in to use your refs on your phone and laptop
- **Works offline** once it has been opened, and can be added to your home screen like an app
- **Sakura theme** in light and dark mode
- **Mochi:** a little cat who keeps you company while you work

## How it works

- `index.html` is the whole app (HTML, CSS and JavaScript, no frameworks).
- `sw.js`, `manifest.webmanifest` and the icons let it work offline and install like an app.
- Refs are saved in your browser (IndexedDB), so it works without an account.
- If you sign in with ☁️, your refs are also synced to a private Supabase database. Each account only sees its own refs.
- Back up and restore your data anytime from the ⋯ menu.

## Status

Test version. Made by Izza.
