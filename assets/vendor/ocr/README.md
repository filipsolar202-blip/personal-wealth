# Local OCR dependencies

- Tesseract.js 6.0.1: https://github.com/naptha/tesseract.js/tree/v6.0.1 (Apache-2.0, LICENSE.txt).
- Tesseract.js-core 6.0.0: https://github.com/naptha/tesseract.js-core (Apache-2.0; generated LSTM core includes its WASM payload).
- Czech language: https://github.com/tesseract-ocr/tessdata_fast/blob/main/ces.traineddata (Apache-2.0), retrieved 2026-12-07.

No CDN or remote OCR API is called at runtime. Standalone HTML embeds worker, WASM core and Czech model. OCR images and extracted raw text are not persisted.

One narrowly scoped local patch to worker.min.js fixes object-language initialization: `a.map(function(t){return typeof t==='string'?t:t.data}).join('+')` now uses `t.code` instead of `t.data`. The loader already writes an object's binary `data` under its `code`; initialization must use that code. Verified on a real Czech screenshot through local web and exported file:// HTML. Offline worker prepends the core to avoid file-origin blob importScripts restrictions.
