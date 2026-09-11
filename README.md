# Google Image Downloader

[![Latest release](https://img.shields.io/github/v/release/21Suspect/google-image-downloader?display_name=tag&sort=semver)](https://github.com/21Suspect/google-image-downloader/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/21Suspect/google-image-downloader/total)](https://github.com/21Suspect/google-image-downloader/releases)
[![License: MIT](https://img.shields.io/badge/original_code-MIT-ffc124.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Chrome%20extension-45d6c7.svg)](#installation)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/21suspect)

A specialized Chrome Extension designed for use on **Google Images** to automate the process of downloading many high-resolution images from Google Image Search. Originally developed to populate a massive architectural database, this tool uses visual analysis and simulated interactions to find the best available versions of images on Google Search.

## Features

- **Batch Processing**: Input a list of keywords (separated by semicolons) and let the extension handle the searching and downloading.
- **Visual Intelligence**: Navigates through search results, clicks on thumbnails, and waits for high-resolution versions to load before capturing.
- **Configurable Settings**:
  - Define custom download subfolders.
  - Set the number of images per search term.
  - Adjust timing buffers for page loading and HD resolution rendering.
- **Smart Logic**: Avoids low-res thumbnails and specifically targets source URLs for the highest quality.
- **Progress Monitoring**: Real-time console-style log and progress bar within the extension popup.

## Installation

1. Download or clone this repository to your local machine.
2. Open Google Chrome and navigate to `chrome://extensions/`.
3. Enable "Developer mode" in the top right corner.
4. Click "Load unpacked" and select the `image_downloader_extension` folder.

## How to Use

1. Click the extension icon in your browser toolbar.
2. Enter your search keywords separated by semicolons (e.g., Eiffel Tower; Colosseum).
3. Set the number of images desired per search.
4. (Optional) Specify a subfolder name.
5. Click "Start Download".
6. Keep the Google Search tab that opens in focus for best results.

## License

MIT
