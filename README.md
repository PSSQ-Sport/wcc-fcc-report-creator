# WCC / FCC Report Creator

Builds a **Site Inspection Report (WCC or FCC)** as a PowerPoint (`.pptx`) in the Public Works Authority ROMD format.
It runs entirely in the browser: no server, nothing is uploaded anywhere.

## What it does
- Choose **WCC / FCC**, **permit type** (Emergency, Normal, Occupancy) and **Acceptable / Not Acceptable**.
- **Service authority, contractor and project** lists are saved in the browser (`localStorage`) and stay there when the tool is updated. A new name is saved when you press Save or download a report. Each browser keeps its own lists; clearing its site data removes them. Project has an **N/A** option.
- **Sr. Engineer** is fixed: Shahzad Khan, Kareem Ahmed, Hani Abuhamaid.
- Add the site photos: they are **arranged by the time taken** (EXIF date, else file date) and can be reordered.
- **Location slide:** the Qatar map is marked automatically (red dotted box + "Site Location" tag) from GPS data (or, without GPS, from the zone number or municipality name in Location), and your site close-up images (at least one is required) go in the right half. For **several locations**, add one image for each (up to 8): they are stacked with a thin line between them. Paste them or choose files, then tap the highlighted polygon in each preview to place its "Location" label. An image that shows several polygons can have several labels.
- **Remark below each photo:** the box shows only when a defect was observed or after pressing "Add comment", where you can pick common comments or type your own; it is printed in a bar at the bottom of that photo's slide. Inside claude.ai the photos are checked for defects as soon as they are added, and comments from the `COMMENTS` list in `index.html` are filled in for you to check. This does not run on GitHub Pages, which says so and leaves the comments to you. To add a common comment, add an entry to that list. Tap a photo to choose where its "Acceptable" / "Not Acceptable" label points (up to 3 places); a suggested defect is marked for you. Defects without a common comment (damaged traffic signs, other road assets; the `CHECKS` list) are only pointed out on the page, not printed. A warning, with a button to change the result, shows when a remark describes a defect but the result is Acceptable.
- **Label on each photo:** every photo has its own label, so one report can mix them. A photo with a defect comment gets "Not Acceptable" and its lines are printed as bullets; on a Not Acceptable report, photos without a defect get "Acceptable" when defects are marked on others; the "Acceptance criteria 6" remark gets no label. You can change it under each photo.
- Final slide wording follows the result:
  - Acceptable: "The site was inspected and found satisfactory." / "We can issue the WCC|FCC under RO Application No. ..."
  - Not acceptable: "The site was inspected and found unsatisfactory." / "We cannot issue the WCC|FCC under RO Application No. ..."
- **Approval note** (Acceptable WCC only): choose one of three wordings, or "No note". It is written as the blue note on the General Information slide and as the last note on the final slide.

## Run it
Open `index.html` in a browser, or host it with **GitHub Pages**:
1. Push these files to a GitHub repository.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Open `https://<your-user>.github.io/<repo>/`.

## Notes
- The **date, location, RO number and GPS stamped on photos** are read automatically when you add the photos. Inside claude.ai Claude reads them; on GitHub Pages the page reads them in your browser with [Tesseract.js](https://github.com/naptha/tesseract.js) text recognition (about 10 MB downloaded the first time; photos never leave your device). Location is "Zone NN", or the municipality name when no zone is stamped. When the photos state **several RO numbers or zones**, on one photo or on different photos, all of them are filled in (e.g. "610110 & 795979", "Zone 3 & 5") and one box on the Qatar map covers all the areas. Always check the fields.
- The Qatar map position is an **approximate** conversion of GPS to the map image (about 10 km), meant to show the general zone area only.
- JPEG/PNG photos only (HEIC is not supported).
- Uses [JSZip](https://stuk.github.io/jszip/) from cdnjs to write the `.pptx`.
