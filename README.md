# PDF to Excel Converter (GitHub Pages) — OCR edition

## Features
- Local browser processing: the selected PDF is not uploaded to an application server.
- Extracts selectable PDF text.
- Optional OCR for scanned/image-only pages using Tesseract.js.
- OCR languages: Bengali + English, Bengali, or English.
- Creates one worksheet per page plus an `All Pages` summary sheet.
- Exports `.xlsx`.

## Deploy
1. Create a GitHub repository (for example `pdf-to-excel`).
2. Upload `index.html` to the repository root.
3. Go to **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Open the published GitHub Pages URL.

## Important limitations
- OCR is slower than text extraction. A 211-page scanned PDF can take a long time.
- Bengali OCR accuracy depends on scan quality, font, skew, contrast, and resolution. Review the resulting Excel file.
- OCR language data and JavaScript libraries are downloaded from public CDNs; internet access is required.
- The PDF itself is processed in the browser and is not uploaded to a server.
- 100MB+ PDFs may exceed available browser memory, especially on mobile devices. Use a modern desktop browser and close other tabs.
- The current OCR output places recognized text one line per Excel row. It does not perfectly reconstruct complex table cells, merged cells, or column structure.
- Scanned PDFs are image-based; OCR recognition is not guaranteed to be 100% accurate.
