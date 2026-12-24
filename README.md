# Smart Document Reader for Visually Impaired Users

A Python-based assistive desktop application that converts PDF and TXT documents into speech, making digital information more accessible to visually impaired and low-vision users.

## About the Project

The Smart Document Reader is designed to help users access digital documents without depending entirely on visual reading. It extracts text from PDF and TXT files and converts the content into audible speech using Microsoft SAPI.

The application provides a simple graphical interface with audio controls and customizable speech settings to improve the reading experience.

## Features

- Read PDF and TXT documents.
- Convert document text into speech.
- Play, Pause, Resume and Stop controls.
- Select available system voices.
- Adjust speech speed and volume.
- Display currently processed text in large font.
- Drag-and-drop document loading.
- Spoken announcements for application events.
- Background processing using QThread to keep the interface responsive.

##  Technologies Used

- Python – Main programming language.
- PyQt5 – Graphical user interface.
- PyMuPDF (Fitz) – PDF text extraction.
- Microsoft SAPI – Text-to-speech conversion.
- pywin32 – Windows COM integration.
- pythoncom – COM initialization.
- NumPy and Matplotlib – FFT based audio analysis and visualization.
- FastAPI – Backend services (where applicable).

## 📸 Screenshots

## 📸 Application Screenshots

### Main Application Window
![Main Window](main%20window.png)

### Document Reading Interface
![Document Reading](read%20loud%202.png)

### Speech Controls
![Speech Controls](Control.png)

## ⚙️ Installation

Step 1: Clone the repository


git clone https://github.com/Rachitaa30/Smart-Document-Reader-for-Visually-Impaired.git


step 2: Open the project folder


cd Smart-Document-Reader-for-Visually-Impaired


Step 3: Install dependencies



pip install -r requirements.txt


Step 4: Run the application


python main.py


## Requirements

- Windows operating system.
- Python 3.x.
- Minimum 4 GB RAM recommended.
- Speakers or headphones.
- Microsoft SAPI-compatible speech voices.

## DSP Concepts

The project explores digital audio processing concepts such as:

- Digital audio signal representation.
- Sampling.
- Time-domain representation.
- Fast Fourier Transform (FFT).
- Frequency-domain analysis.
- Audio amplitude and volume control.

## Future Improvements

- OCR support for scanned PDF documents.
- Voice-controlled navigation.
- Multilingual text-to-speech.
- AI-powered document summarization.
- Support for DOCX and EPUB files.
- Advanced audio filtering and speech enhancement.

## Project Objective

To develop a simple and accessible document-reading application that reduces dependence on visual interaction and helps visually impaired users access digital information through speech.

##  Author

Rachita Yadav

Electronics and Communication Engineering Student

- GitHub: [Rachitaa30](https://github.com/Rachitaa30)

---

*Built with Python to make digital information more accessible.* ❤️
