WD TECH SOLUTIONS — WEBSITE ASSETS & GITHUB UPLOAD GUIDE
========================================================

PROJECT STRUCTURE
-----------------
WD-TECH-SOLUTIONS/
├── index.html                  (Optimized website: ~405 KB, down from 32.94 MB)
├── image-manifest.json         (Full inventory of all 284 extracted & optimized images)
├── README-ASSETS.txt           (This guide)
└── assets/
    ├── image-manifest.json     (Copy of manifest inside assets/)
    └── images/
        ├── branding/           (WD Tech Solutions transparent PNG logo)
        ├── banners/            (Splash screen & 3 hero showcase images in WebP)
        ├── iphone/
        │   ├── iphone-12/
        │   ├── iphone-13/
        │   ├── iphone-14/
        │   ├── iphone-15/
        │   ├── iphone-16/
        │   ├── iphone-17/
        │   └── iphone-18/
        ├── google-pixel/       (One folder per Pixel model)
        ├── samsung/            (One folder per Samsung Galaxy model)
        └── other/              (Customer delivery proof photos in WebP)

HOW TO UPLOAD TO GITHUB & ENABLE GITHUB PAGES
---------------------------------------------
IMPORTANT: Always upload BOTH index.html AND the entire assets/ folder together!
Because images are no longer embedded inside index.html, GitHub Pages needs the
assets/ folder in the exact same directory as index.html.

Option A — Using GitHub Web Interface (Easiest):
1. Open your GitHub repository in the browser.
2. Click "Add file" -> "Upload files".
3. Open the WD-TECH-SOLUTIONS folder on your computer, select:
   - index.html
   - assets/ (drag the whole folder)
   - image-manifest.json
   - README-ASSETS.txt
4. Drag and drop them into GitHub and click "Commit changes".
   (Note: GitHub web upload supports up to 100 files per drag-and-drop; if you see a
   file-count limit warning, use Option B below or upload assets/images/ brand folders
   one by one: branding+banners+other, then iphone, then google-pixel, then samsung.)

Option B — Using Git CLI or GitHub Desktop (Recommended for 284+ files):
1. Copy the contents of WD-TECH-SOLUTIONS/ into your local repo folder.
2. Run:
     git add .
     git commit -m "Optimize website: extract images to WebP and enable lazy loading"
     git push origin main
3. On GitHub, go to Settings -> Pages -> Source: Deploy from branch (main / root).
4. Within 1–2 minutes your live site will load at https://<username>.github.io/<repo>/

HOW TO ADD A NEW PHONE MODEL LATER
----------------------------------
1. Save its WebP images into the matching folder under assets/images/ (all lowercase,
   no spaces, e.g. ./assets/images/iphone/iphone-19/iphone-19-pro-front-back.webp).
2. Add a product card <div class="pc" ...> inside <div class="product-grid" id="pg">
   with loading="lazy" decoding="async".
3. Add its views to WD_PRODUCT_GALLERIES in index.html so the interactive gallery works.
4. For eligible iPhones, the loan calculator automatically reads the new card price!

BACKUP LOCATION
---------------
A complete untouched backup of your original 32.94 MB index.html and all raw
pre-optimization images is saved separately in:
  WD-TECH-SOLUTIONS-BACKUP/
