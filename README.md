<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="Debate Marksheet. A Bangla scoresheet for parliamentary debate, as a PDF." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  An adjudicator's marksheet for a Bangla parliamentary debate round, as a single web page. Fill in the round, the teams, each speaker's marks and the result, then press <strong>Export PDF</strong> to get an A4 sheet ready to print or share. Labels are in Bangla with English alongside.
</p>

<p align="center">
  <img alt="One HTML file" src="https://img.shields.io/badge/one%20HTML%20file-no%20build-15181c?style=flat-square">
  <img alt="Export: A4 PDF" src="https://img.shields.io/badge/export-A4%20PDF-15181c?style=flat-square">
  <img alt="Bangla and English" src="https://img.shields.io/badge/labels-বাংলা%20%C2%B7%20English-c2410c?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

<p align="center">
  <img alt="The blank marksheet: a tournament logo, fields for date, venue and round, a box for the motion, speaker tables for the government and opposition teams with a total row each, reply speech tables for both sides, boxes for the winning team, the margin and the best speaker, and signature lines for the chief adjudicator and two panelists." src="docs/media/marksheet.webp" width="640">
</p>

## What's on the sheet

| Part | Fields |
|---|---|
| Round | তারিখ (date), ভেন্যু (venue), রাউন্ড (round) and the প্রস্তাব (motion) |
| সরকার দল (Government) | Team name; speaker name and marks for প্রধানমন্ত্রী (PM), উপ-প্রধানমন্ত্রী (DPM) and হুইপ (Whip); total marks |
| বিরোধী দল (Opposition) | Team name; speaker name and marks for বিরোধী দলীয় নেতা (LO), উপ-নেতা (DLO) and হুইপ (Whip); total marks |
| যুক্তিখণ্ডন পর্ব (Reply speeches) | Speaker and marks for each side's reply |
| Result | বিজয়ী দল (winning team), জয়ের ব্যবধান (margin) and সেরা বক্তা (best speaker) |
| Sign-off | Lines for the প্রধান বিচারক (chief adjudicator) and two সহকারী বিচারক (panelists) |

Every field is a text box, so you type the totals and the margin yourself; the sheet does not calculate them.

## Use it

1. Download [`index.html`](index.html) and open it in a browser.
2. Fill in the fields.
3. Press **Export PDF**. The file `Debate Marksheet.pdf` is saved as one A4 portrait page.

The PDF is made in the browser by [html2pdf.js](https://github.com/eKoopmans/html2pdf.js), loaded from a CDN, so exporting needs an internet connection. The page and its logo are otherwise self-contained in the one file.

To use the sheet for a different tournament, replace the base64 logo image near the top of `index.html`.

## License

[MIT](LICENSE)
