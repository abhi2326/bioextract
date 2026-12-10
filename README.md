# BioExtract — website package

## Run locally (macOS, Windows or Linux)
1. Extract the ZIP.
2. Open `bioextract/index.html` in a browser for a quick preview.
3. Recommended: open Terminal in the extracted `bioextract` folder and run `python3 -m http.server 8000` (Windows: `py -m http.server 8000`). Open http://localhost:8000/. Serving via HTTP makes enquiry basket persistence more reliable than opening individual files directly.

## Deploy
Upload the **contents** of the `bioextract` folder to your static hosting document root. No npm, build step, database, or framework is required. Configure the host to use `404.html` for missing URLs. The website is not yet deployed.

## What's included
- Ten HTML templates from the supplied markdown, with shared responsive CSS and JavaScript reconstructed because the referenced Batch 1 assets were not supplied.
- 42 ingredient records; filterable catalogue, grid/table toggle, individual product routes, carousel, mobile navigation, and local-storage enquiry basket.
- Product cards, product detail pages, and the About page's range cards use ingredient-specific reference photos from Wikimedia Commons and compound structure images from PubChem. Images may be resized, cropped, or converted for display. These are not BioExtract product or facility photos; linked source and licence credits are listed on About. Homepage and other editorial sections retain local SVG illustrations. Google Fonts and the optional embedded Google Map need internet access. The original HTML's social sharing image URL is also external.
- Enquiry and contact forms validate inputs and prepare a `mailto:` draft addressed to sales@bioextract.co.in. They do not transmit a message directly, store leads on a server, or verify delivery. Connect an approved form backend before production if automatic submissions are required.

## Edit content
- `assets/js/data.js`: product names, categories, source, active, test method and application fields.
- `assets/js/app.js`: shared header/footer, filters, slideshow, product detail, enquiry basket and mail draft.
- `assets/css/styles.css`: layout, colors, fonts and responsive styles.
- `assets/images/`: bundled editorial SVGs and locally served product reference images. Review the About page's source and licence credits before reuse; replace references with approved company photography if available.

## Catalogue provenance and launch checklist
Product names and available test-method/active fields were reconstructed from the supplied HTML and BioExtract's public catalogue:
- https://bioextract.co.in/extracts/
- https://bioextract.co.in/nutraceutical-ingredients/
- Carotenoid names are from the supplied HTML.
Unknown specifications are shown as on request rather than guessed. Confirm all product specifications, applications, capacity and certification claims with BioExtract before publication. Application categories are limited to those explicitly populated in the reconstructed dataset. Review the public website's old links and configure redirects, official logo, photography, privacy notice and form backend as appropriate.

## Verification
All 10 HTML templates were extracted; local file references and JavaScript syntax were checked. Automated browser navigation was blocked by the runtime's browser policy, so end-to-end visual and interaction testing has not been completed. Test on your own browser before deployment.
