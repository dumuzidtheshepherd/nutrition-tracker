# Nutrition tracker

A calorie and macro tracker that installs on iPhone (and Android) as a home-screen web app.

- Calendar that opens on today; pick any day to see and log its foods
- Daily totals for calories, protein, carbs and fat against your goals, plus fiber, sugar and sodium
- Barcode scanning with the phone camera (or a photo, or by typing the number)
- Looks foods up in [Open Food Facts](https://world.openfoodfacts.org) and [USDA FoodData Central](https://fdc.nal.usda.gov)
- Barcodes not found in either can be added once from the label and are remembered
- Works offline once opened; data stays on the device, with export and import for backups

## Install on iPhone

1. Turn on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
2. Open the Pages address in **Safari**, tap **Share → Add to Home Screen**.
3. Launch it from the icon and allow camera access when you first scan.

## Notes

- USDA search uses the public `DEMO_KEY` by default. A free personal key from
  https://fdc.nal.usda.gov/api-key-signup raises the rate limit; paste it in Settings.
- Barcode decoding uses [ZXing](https://github.com/zxing-js/library) (`zxing.min.js`, Apache-2.0),
  or the browser's built-in `BarcodeDetector` where available.
- No build step: it's plain HTML, CSS and JavaScript.
