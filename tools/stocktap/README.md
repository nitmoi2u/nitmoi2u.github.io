# stocktap
**by nitmoi** · necessity is the mother of invention

**Status:** v1 built
**Category:** Stock management
**Privacy:** Counts and products are stored in the browser. A barcode that is not already saved is sent to Open Food Facts (world.openfoodfacts.org) to look it up; this can be turned off on the scan tab. Counts are never sent.

---

## Origin
Built because every bar and restaurant still does stock counts on clipboards or spreadsheets. Scan it, tap the count, done.

---

## How the cache works
- First scan: hits Open Food Facts API (free, no key needed) and pulls name, brand, size, category. Only if the lookup switch is on.
- Every later scan: instant, no internet needed once the page is open, served from localStorage
- Stale threshold: 30 days. Products tab flags stale items, one-tap refresh
- Manual entry: products not found on Open Food Facts are saved permanently and never refreshed (source = manual)
- Offline entry: products typed in because Open Food Facts could not be reached are marked "not checked yet" and are checked on the next refresh (source = offline)

---

## What it does (v1)
- Scan tab: type a barcode (or use a USB/Bluetooth scanner that types into the box) → product lookup → quantity +/− → add to count. No camera scanning yet.
- Count tab: live count with category filter, +/− and remove per item, named counts, save to history
- History tab: all saved counts, per-count CSV export, delete a count, full JSON backup and import, delete all stocktap data
- Products tab: full cache view, stale indicators, bulk refresh, clear cache

## Export formats
- CSV: product, brand, size, category, quantity, barcode. Every cell quoted; cells starting with = + - @ get a leading apostrophe so spreadsheets do not run them as formulas. Excel may still drop leading zeros from barcodes when opening the file directly; import the column as text to keep them.
- JSON: full backup including saved products. "load backup JSON" on the history tab imports it on another device and keeps what is already there.

---

## TODO before launch
- [ ] Add camera barcode scanning (library must be committed to the repo, not loaded from a CDN)
- [ ] Write Gumroad listing copy
- [ ] Write Reddit launch post (r/bartenders, r/restaurantowners, r/smallbusiness)

---

## v2 Roadmap
- Camera barcode scanning (no manual typing)
- Variance report: compare two counts, flag losses
- Par level per product (alert when below threshold)
- Supplier notes per product
- Multi-location support
