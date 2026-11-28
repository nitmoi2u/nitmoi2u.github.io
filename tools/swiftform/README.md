# swiftform
**by nitmoi** · necessity is the mother of invention

**Status:** v1.1 built, branding applied
**Category:** Document tools
**Privacy:** All data processed locally. Files never uploaded, never stored

---

## Origin
Built out of frustration at paying for Adobe Acrobat just to fill in a form. A single HTML file that does the job without the subscription.

---

## What it does
- Open a PDF in the browser; every page is drawn with pdf.js
- Add text boxes on any page (added to the page in the middle of the screen)
- Draw a signature with mouse, pen or finger
- Drag text and signatures with mouse or touch; select one to make it smaller, bigger or delete it
- "download filled PDF" writes the text (as real PDF text, Helvetica) and signature into a copy of the original PDF with pdf-lib. Rotated pages and any page size are handled. Characters Helvetica cannot show (emoji, some accents) are written as a picture of the text.
- Printing from the browser prints just the pages with what you added
- Everything runs locally: no server, no upload, no data retention

## Limits
- Runs from the website (https://nitmoi2u.github.io/tools/swiftform/swiftform.html), not from a downloaded copy: pdf.js is an ES module and browsers block those on pages opened from a file. Opened from a file, the page says so instead of failing silently.
- Password-protected PDFs cannot be opened or saved
- Text and signatures stay on the page they were added to
- The PDF's own form fields are not filled; text is placed on top of the page
- On a phone the page is shown at its real proportions, so text boxes are small; pinch to zoom

---

## Files
- `swiftform.html`: the tool
- `vendor/`: pdf.js 6.5.438 legacy build with its wasm image decoders (Apache 2.0 and the licences in vendor/wasm) and pdf-lib 1.17.1 (MIT). Stored here so nothing is loaded from a CDN. See vendor/README.txt.

---

## Branding
- Applied: nitmoi wordmark and tool name in header, core blue / ice colours, privacy badge
- [ ] Add "part of the nitmoi bundle" CTA in footer

---

## TODO before launch
- [ ] Test on mobile browsers
- [ ] Write Gumroad listing copy
- [ ] Write Reddit launch post

---

## v2 Roadmap
- Typed signature fonts (not just drawn)
- Highlight and strikethrough annotations
- Save annotation session as JSON (restore later)
