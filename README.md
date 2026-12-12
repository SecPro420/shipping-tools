# Shipping tools

Two browser-based tools for shipping orders. Each is a single HTML file that works online or fully offline. Labels and order lists stay on your device and are never uploaded.

## Open the apps

**https://secpro420.github.io/shipping-tools/**

- **[Open Label to PDF](https://secpro420.github.io/shipping-tools/label-to-pdf.html)**: turn shipping labels (PDF, PNG, JPG, HEIC, TIFF and more) into one PDF with one label per page, for 4×6 label printers or plain paper.
- **[Open Shipment Lookup](https://secpro420.github.io/shipping-tools/shipment-lookup.html)**: load an order list CSV, then scan a label (camera, phone, USB/Bluetooth scanner or label file) to see which order and items are in the package.

The files listed above on this page are the apps' code. Use the links here to open and use them.

## Use offline

Download `label-to-pdf.html` or `shipment-lookup.html` and double-click it. It opens in Chrome, Edge, Safari or Firefox on Windows or Mac.

## Bundled libraries

These open-source libraries are built into the HTML files so the tools work offline:

- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 (MIT)
- [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0)
- [heic2any](https://github.com/alexcorvi/heic2any) 0.0.4 (MIT), which includes libheif (LGPL-3.0)
- [UTIF.js](https://github.com/photopea/UTIF.js) 3.1.0 (MIT)
- [pako](https://github.com/nodeca/pako) 2.1.0 (MIT and Zlib)
- [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.8 (MIT), built from [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) (Apache-2.0)
- [Tesseract.js](https://github.com/naptha/tesseract.js) 7.0.0 with tesseract.js-core 7.0.0 and English data from @tesseract.js-data/eng 1.0.0 (Apache-2.0)
