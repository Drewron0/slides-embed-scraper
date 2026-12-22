# Slide Embed to Searchable PDF

A Python tool that captures an embedded slide deck with Selenium and adds a searchable text layer to the PDF using Tesseract OCR and ReportLab.

## Export a deck

Install Chrome or Chromium, Tesseract OCR and Python. The [GitHub Actions workflow](.github/workflows/run_scrapper.yml) uses Python 3.12. Make sure `tesseract` is available on your PATH.

```sh
python -m pip install -r requirements.txt
```

Set `SLIDE_URL` to an embed URL you have permission to export. Set `PDF_NAME` to choose a filename, or leave it unset for `output.pdf`. Then run `python export_slides.py`.

## Check the PDF

Compare the first and last slides with the source and search for a distinctive phrase. OCR can miss small labels, equations and low-contrast text.

The workflow also accepts a URL and output name and uploads the resulting PDF as an artifact. Use local execution for private decks and keep private links out of workflow inputs.
