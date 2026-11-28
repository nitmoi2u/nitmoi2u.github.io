Third-party libraries used by swiftform.html, kept here so the page never loads code from another site.

pdf.min.mjs, pdf.worker.min.mjs
  pdf.js (Mozilla), package pdfjs-dist 6.5.438, legacy build (older browser support), ES modules.
  Licence: Apache 2.0, see LICENSE-pdfjs.txt.
  Used to draw each PDF page on screen. Because these are ES modules, swiftform must be opened
  from the website (https://nitmoi2u.github.io/...), not from a downloaded file: browsers block
  ES modules on file:// pages.

wasm/
  The wasm folder from the same pdfjs-dist 6.5.438 package, unmodified, with the licence files
  that ship in it. pdf.js uses openjpeg.wasm (JPEG 2000 images), jbig2.wasm (JBIG2 images, common
  in scanned documents) and qcms_bg.wasm (colour profiles). The *_nowasm_fallback.js files are used
  when a browser cannot run WebAssembly. quickjs-eval.* is only for PDF form scripting, which
  swiftform does not switch on, so it is never loaded.

pdf-lib.min.js
  pdf-lib 1.17.1 (Andrew Dillon). Unmodified. Its last line points to a source map that is not
  included; browsers only ask for that file when developer tools are open, and only from this site.
  Licence: MIT, see LICENSE-pdf-lib.md.
  Used to write the text and signature into a copy of the original PDF for download.

All files are unmodified copies from the npm packages.
