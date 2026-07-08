# Image to Text Converter (OCR)

This is a simple Python-based tool that leverages Tesseract OCR to extract text from images. It's designed to be straightforward and efficient for converting visual information into editable text, primarily for English language content.

## Features

-   **Image to Text Conversion**: Accurately extracts text from various image formats.
-   **Language Support**: Configurable for different languages (defaulting to English).
-   **Command-Line Interface**: Easy to use via the terminal for quick conversions.

## Installation

To get started with this tool, follow these steps:

1.  **Install Tesseract OCR Engine**:

    Tesseract is the core OCR engine. You need to install it on your system. For Debian/Ubuntu-based systems, you can use:

    ```bash
    sudo apt-get update
    sudo apt-get install tesseract-ocr
    sudo apt-get install tesseract-ocr-eng # For English language support
    ```

    For other operating systems, please refer to the [Tesseract OCR documentation](https://tesseract-ocr.github.io/tessdoc/Installation.html).

2.  **Install Python Dependencies**:

    It's recommended to use a virtual environment.

    ```bash
    pip install -r requirements.txt
    ```

## Usage

To convert an image to text, run the `ocr_tool.py` script from your terminal:

```bash
python ocr_tool.py <path_to_your_image.png>
```

**Example:**

```bash
python ocr_tool.py sample.png
```

### Specifying Language

If your image contains text in a language other than English, you can specify it using the `--lang` argument (e.g., `fra` for French, `deu` for German). Make sure you have the corresponding Tesseract language pack installed.

```bash
python ocr_tool.py image_in_french.png --lang fra
```

## Contributing

We welcome contributions! If you have suggestions for improvements, bug reports, or new features, please feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
