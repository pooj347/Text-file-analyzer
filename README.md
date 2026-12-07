# Text File Analyzer

A Python-based menu-driven application for analyzing `.txt` files, searching for text, and converting text into speech.

## Features

- Display the current working directory and available files
- Analyze a text file
- Count lines, characters, words, and unique number of words
- Count special characters
- Count lowercase and uppercase letters
- Search for a word or phrase in a text file
- Convert text-file content to speech using Google Text-to-Speech (gTTS)
- Simple interactive menu

## Tech Stack

- Python
- `os`
- `collections`
- `string`
- `gTTS`

## Project Structure

```text
text-file-analyzer/
├── text_analyzer.py
├── sample.txt
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

1. Install Python 3.7 or above.
2. Clone this repository.
3. Install the required package:

```bash
pip install -r requirements.txt
```

## How to Run

```bash
python text_analyzer.py
```

Place a `.txt` file in the project directory and select the required option from the menu.

## Menu

1. Current Working Directory & Files
2. File Details
3. Find a String from the File
4. Text to Voice
5. Exit

> The Text to Voice feature requires an internet connection because it uses gTTS.

## 📸 Screenshots

### Main Menu
![Main Menu](screenshots/main%20menu.jpeg)

### File Details
![File Details](screenshots/file%20details.jpeg)

### String Search
![String Search](screenshots/search%20a%20string.jpeg)

### Text to Voice
![Text to Voice](screenshots/text%20to%20audio.jpeg)

## Learning Outcomes

This project demonstrates practical use of Python file handling, strings, collections, operating-system utilities, text analysis, and text-to-speech functionality.

## Author

**Poojaa Thirunavukarasu**

- GitHub: [@pooj347](https://github.com/pooj347)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/poojaa-thirunavukarasu/)
- Portfolio: [Beyond Code.](https://pooj347.github.io/poojaa-techfolio/)
