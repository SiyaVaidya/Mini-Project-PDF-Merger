# PDF Merger

A simple command-line utility to merge multiple PDF files into a single PDF document.

## Description

This Python script allows users to combine multiple PDF files into one merged PDF file. The program prompts the user to specify how many PDFs they want to merge and then asks for the name/path of each PDF file. All specified PDFs are merged in the order provided and saved as `Merged-pdf.pdf`.

## Requirements

- Python 3.x
- PyPDF2 library

## Installation

1. Ensure you have Python installed on your system.
2. Install the required dependency using pip:

```bash
pip install PyPDF2
```

## Usage

Run the script from the command line:

```bash
python main.py
```

### Steps:

1. When prompted, enter the number of PDFs you want to merge
2. Enter the name/path of each PDF file when asked
3. The script will merge all PDFs in the order provided
4. The merged PDF will be saved as `Merged-pdf.pdf` in the same directory

### Example:

```
Enter how many PDFs you want to merge: 3
Enter the name of pdf 1 : file1.pdf
Enter the name of pdf 2 : file2.pdf
Enter the name of pdf 3 : file3.pdf
```

The output file `Merged-pdf.pdf` will contain all three PDFs merged in sequence.

## Output

- **File Name**: `Merged-pdf.pdf`
- **Location**: Same directory as the script

## Notes

- Ensure all PDF file names/paths are correct and accessible
- PDFs are merged in the order they are entered
- The output file will overwrite any existing `Merged-pdf.pdf` file in the directory

## License

This project is open source and available for personal and educational use.
