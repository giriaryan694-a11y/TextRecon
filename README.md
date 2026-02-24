# TEXTRECON 👁️

**100% Client-Side, Privacy-First OCR for Images & Videos.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Try_It_Now-00ff88?style=for-the-badge)](https://giriaryan694-a11y.github.io/TextRecon/)

TEXTRECON is a lightweight, modern web application that extracts text from images and videos directly in your browser. Built with a zero-trust privacy model, it ensures that your sensitive documents and media never leave your device. 

**Live URL:** [https://giriaryan694-a11y.github.io/TextRecon/](https://giriaryan694-a11y.github.io/TextRecon/)

---

## 🛡️ Core Philosophy

- **Privacy First:** Zero data upload. No backend servers, no third-party API calls, and no telemetry.
- **Client-Side Processing:** All Optical Character Recognition (OCR) computation happens locally using WebAssembly.
- **Offline Capable:** Once the Tesseract.js engine is cached by your browser, the tool works completely offline.

## ✨ Features

- **Image & Video Support:** Extracts text from static images or automatically samples frames from videos to pull text across the timeline.
- **Smart Video Sampling:** Intelligently divides video duration to extract frames without crashing the browser's memory footprint.
- **Modern UI:** Sleek, dark-mode glassmorphism interface.
- **Drag & Drop:** Easy file handling for a seamless user experience.
- **One-Click Copy:** Quickly copy the extracted text to your clipboard.

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (No heavy frameworks)
- **OCR Engine:** [Tesseract.js](https://tesseract.projectnaptha.com/) (running strictly via Cloudflare CDN)
- **Processing:** Web Workers & HTML5 `<canvas>` for video frame manipulation.

## 🚀 Local Usage

Because TEXTRECON has no backend, running it locally is incredibly simple:

1. Clone this repository or download `index.html`.
2. Open `index.html` directly in any modern web browser.
3. *Note: For the absolute best performance, you can serve it via a local server (like VS Code's Live Server or Python's `http.server`), but it is not strictly required for basic image OCR.*

## 🔒 Privacy Statement

This application **does not** collect, store, or transmit any user data. 
Files uploaded to TEXTRECON are processed temporarily in the browser's volatile memory using `URL.createObjectURL()` and are immediately discarded when the session ends or the page is refreshed.

## 🔮 Future Expandability

The current architecture is designed to be easily extendable. Planned future updates include:
- Multi-language support (currently defaults to English).
- Canvas-based image preprocessing (contrast/brightness adjustments) to improve OCR accuracy on low-quality scans.
- Progressive Web App (PWA) configuration for native mobile installation.

---

**Made by [Aryan Giri](https://github.com/giriaryan694-a11y)**
