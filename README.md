# Summarize Text From Image

Free, open-source web tool that reads text from an image and gives you a short summary — **entirely in your browser**. Your image is never uploaded.

**Live tool:** https://tools.thecitedbrand.com/summarize-text-from-image/

![Summarize Text From Image](screenshot.png)

## How it works

1. Add up to 10 images: drop them, click to choose, paste a screenshot with Ctrl+V, or use your camera.
2. [Tesseract.js](https://github.com/naptha/tesseract.js) reads the text (OCR) on your device. English and Spanish are supported.
3. The summary is **extractive**: every sentence is scored by its key words and position, and the strongest sentences are kept in their original order and wording. Nothing is rewritten or invented.

Click any summary line and the exact source sentence lights up in the extracted text, so every line can be verified. If OCR misreads a word, fix it in the extracted-text box and re-summarize.

Summary modes: **3 key sentences**, **short paragraph**, or **key points + keywords**. Copy or download the result as a `.txt` file.

## Honest limits

- It reads words and picks key sentences. It does not understand a photo with no text, and it does not work out numbers inside a chart (chart labels and captions can still be read).
- Messy handwriting, tiny text, low light and strong shadows can cause wrong words. Screenshots, lecture slides, textbook pages and scanned documents work best.
- The summary keeps the original sentences. It is not an AI rewrite.

## Run it yourself

No build step and no server. Open `index.html` in a browser, or serve the folder with any static host:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The only network request is the first-use download of the Tesseract.js OCR engine files from a CDN. Your images and text never leave your device.

## Privacy

No upload, no sign-up, no account, no tracking in this repo version. OCR and summarization run locally in the browser.

## License

MIT — see [LICENSE](LICENSE).

Built by [Shoaib Hassan Mateen](https://www.thecitedbrand.com/p/about.html) · More free tools at [tools.thecitedbrand.com](https://tools.thecitedbrand.com/)
