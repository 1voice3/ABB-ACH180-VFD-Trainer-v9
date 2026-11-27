ACH180 Trainer with Carrier manuals and 2-speed retrofit guide — flat GitHub Pages upload

Upload every file in this folder to the ROOT of your GitHub Pages repository. Keep all files together in the same directory. The package has no subfolders and contains only .html and .txt files.

Required website files (upload all of these):
  index.html                              trainer home page
  manual.html                             original-document viewer with search/highlights
  ACH180-firmware-manual-base64.txt       original ACH180 firmware manual PDF data
  VFD-13SI-base64.txt                     original Carrier VFD-13SI manual PDF data
  Carrier-2-speed-retrofit-base64.txt     original Carrier 2-speed retrofit guide PDF data
  pdfjs-library.txt                       PDF.js library source
  pdfjs-worker.txt                        PDF.js worker source
  PDFJS-LICENSE.txt                       PDF.js license

README.txt contains these instructions. index.txt and manual.txt are synchronized plain-text reference copies and are not used by the website. Open the site through GitHub Pages (HTTP/HTTPS), not directly as a file:// URL. Keep all TXT support files beside manual.html and do not rename them.

The viewer renders the supplied PDFs with PDF.js so their original page appearance is preserved; it adds page navigation, search within the selected document, highlights for linked/search-selected text, and a return-to-simulator arrow. Use the document selector to switch among all three original documents.

The Carrier 2-speed lesson follows the parameter table in the supplied ACH550/ACH180 Retrofit Guide, including its model-specific values. The VFD-13SI manual contains additional tables for other model/configuration combinations; do not substitute those settings for the dedicated retrofit-guide table.

The ACH180 firmware manual (3AXD50000955893 Rev B, 522 pages), Carrier VFD-13SI manual (88 pages), and Carrier 2-speed retrofit guide (6 pages) are embedded as base64 TXT payloads. Keep PDFJS-LICENSE.txt when redistributing the package.

The Learn tab includes a lesson-specific “Program it for me” shortcut for each category: HVAC macro start-up, Carrier 2-speed retrofit (steps 8 and 9), and PID supply fan. These actions affect the simulator only; they do not control a real drive.