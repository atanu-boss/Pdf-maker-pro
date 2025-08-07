def generate_readme():
    return f"""
# PDF Maker Pro - Responsive PDF Generator & Document Scanner

![PDF Maker Pro Screenshot](screenshot.png)

## Overview

A fully responsive PDF creation tool with document scanner functionality that works entirely in the browser. Users can convert images to PDFs with customizable compression levels, page settings, and layout options.

## Features

- 🖼️ Image to PDF conversion (JPG, PNG)
- 📄 Multiple file merging into single PDF
- ⚙️ Adjustable compression levels (Low, Medium, High)
- 📏 Custom page sizes (A4, Letter, Legal, Auto)
- 🖨️ Portrait/Landscape orientation options
- 📱 Fully responsive design
- 🔍 Live file preview before conversion
- 🚀 Fast client-side processing
- 💰 AdSense integration ready

## Technologies Used

- HTML5, CSS3, JavaScript
- [pdf-lib.js](https://pdf-lib.js.org/) - PDF generation library
- [FileSaver.js](https://github.com/eligrey/FileSaver.js) - Client-side file saving
- [Font Awesome](https://fontawesome.com) - Icons

## Installation

No installation required! This is a client-side web application. Simply:

1. Download the `index.html` file
2. Open it in any modern browser

For hosting:
1. Upload the HTML file to your web server
2. Access it via your domain

## Usage Instructions

1. **Upload Files**:
   - Drag & drop files into the upload zone OR
   - Click "Select Files" to browse

2. **Configure Settings**:
   - Set PDF filename
   - Choose compression quality
   - Select page size and orientation
   - Adjust margins (in mm)

3. **Preview & Generate**:
   - Review your files in the preview panel
   - Click "Generate PDF" to create and download

## AdSense Integration

To monetize with Google AdSense:

1. Replace in the HTML:
   ```html
   data-ad-client="ca-pub-YOUR_PUBLISHER_ID"
   data-ad-slot="YOUR_AD_SLOT_ID"
