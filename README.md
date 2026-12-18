# Persian Speech-to-Text with Python 🎙️

## Overview
This project is a simple Speech-to-Text (STT) application developed using Python. It captures voice input through a microphone, converts Persian speech into text using Google Speech Recognition, and saves the recognized text in a text file.

## Features
- 🎤 Real-time voice input through a microphone
- 🗣️ Persian speech recognition (fa-IR)
- 📝 Speech-to-text conversion
- 💾 Save recognized text in a TXT file
- 📖 Read and display saved text
- ⚠️ Basic error handling for speech recognition

## Technologies & Libraries
- Python
- SpeechRecognition
- PyAudio
- Google Speech Recognition API

## Installation

Install the required libraries:

```bash
pip install SpeechRecognition
pip install PyAudio
```

## Usage

1. Run the Python script.
2. Speak into your microphone.
3. The application captures your voice.
4. Google Speech Recognition converts your speech into Persian text.
5. The recognized text is saved in `speech.txt`.
6. The saved text is displayed in the terminal.

## Project Structure

```text
Persian-Speech-to-Text/
│
├── main.py
├── speech.txt
└── README.md
```

## Example Output

```text
Listening...
Recognizing...
You said: سلام، امروز در حال یادگیری هوش مصنوعی هستم.
Text saved successfully!
```

## Notes
- An active internet connection is required for Google Speech Recognition.
- A working microphone is required.
- The application supports Persian speech recognition using the `fa-IR` language setting.

## Future Improvements
- Support for continuous voice recording
- Add more voice commands
- Improve speech recognition accuracy
- Add a graphical user interface (GUI)

## Author
Somayeh Naseri
