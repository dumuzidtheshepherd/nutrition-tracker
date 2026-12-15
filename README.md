# Nutrition tracker

A calorie and macro tracker that installs on iPhone (and Android) as a home-screen web app.

- Calendar that opens on today; pick any day to see and log its foods
- Daily totals for calories, protein, carbs and fat against your goals, plus fiber, sugar and sodium
- Barcode scanning with the phone camera (or a photo, or by typing the number)
- Looks foods up in [Open Food Facts](https://world.openfoodfacts.org) and [USDA FoodData Central](https://fdc.nal.usda.gov)
- Barcodes not found in either can be added once from the label and are remembered
- **Photo or describe**: snap a meal or type what you ate, and Claude estimates each component's portion and macros; edit the numbers, then log it as one meal or item by item and optionally save it to your foods
- Works offline once opened; data stays on the device, with export and import for backups

## Install on iPhone

1. Turn on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.
2. Open the Pages address in **Safari**, tap **Share → Add to Home Screen**.
3. Launch it from the icon and allow camera access when you first scan.

## Notes

- Photo and description estimates call the Claude API (model `claude-opus-5-5`) directly from your
  browser with your own Anthropic API key, created at https://console.anthropic.com. The key is stored only
  on your device (Settings) and sent only to `api.anthropic.com`. Each estimate costs roughly a cent or two
  of API usage. Photos are shrunk to at most 1568 px before upload.
- Estimates are approximate: hidden oils, sauces and portion size can move them by 20% or more.

- USDA search uses the public `DEMO_KEY` by default. A free personal key from
  https://fdc.nal.usda.gov/api-key-signup raises the rate limit; paste it in Settings.
- Barcode decoding uses [ZXing](https://github.com/zxing-js/library) (`zxing.min.js`, Apache-2.0),
  or the browser's built-in `BarcodeDetector` where available.
- The Anthropic SDK (`@anthropic-ai/sdk`, MIT) is bundled as `anthropic-sdk.min.js` and only loaded when you use the estimate feature.
- No build step: it's plain HTML, CSS and JavaScript.
