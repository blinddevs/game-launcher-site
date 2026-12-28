# Frame PDF Studio

- File: `index.html` (single file, open it in any browser)
- What it is: A PDF reading and remediation tool built for blind screen reader users: open a PDF, read it, fix its structure, fill forms, export. All processing happens in the browser.
- Author: ripplelearning
- Source: https://github.com/ripplelearning/Frame-PDF-Studio
- Licence: MIT (see LICENSE in this folder)
- Changed here: Bundled pdf.js, its worker (as a blob URL), pako and pdf-lib into the one html file, and pinned the worker URL so it cannot fall back to the CDN. Nothing in the tool itself changed.
- Note: Reading, editing and exporting work offline; the OCR and AI helpers still fetch their models from the network.
- Sound: generated in the browser with WebAudio, nothing external.
- Speech: announces through an aria-live region, so a screen reader speaks the game.
