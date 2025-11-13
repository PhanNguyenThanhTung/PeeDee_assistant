# PeeDee Assistant

## Overview
PeeDee Assistant is a simple voice assistant that listens to user commands and responds with appropriate answers.
It is designed for easy experimentation with voice recognition and speech synthesis.

---

## Key Features
- **Voice recognition:** Listens to user speech commands via microphone
- **Speech response:** Replies with appropriate answers using text-to-speech
- **Lightweight:** Easy to run on any mini PC with Python
- **Simple interaction:** No complex setup, minimal dependencies

## Hardware Used
- Mini PC: Raspberry Pi Model B+
- OLED 0.96 inch via I2C
- PAM8403 6W HiFi 2.0 Class D Speaker and Amplifier Circuit (no volume adjustment)
- Microphone for Raspberry Pi

## Software & Tools
- Programming Language: Python 3.11
- Libraries: SpeechRecognition, pyttsx3 (or gTTS), pyaudio
- APIs: Gemini Flash 2.5 Pro
- IDE: VS Code
- Platform: Linux

## Project Structure
```
PeeDee_assistant/
├─ PeeDee           # Source code files
├─ PeeDee_3D        # Source 3D cover of assistant
├─ demo_PeeDee      # Demo
└─ README.md        # This file
```

## Getting Started

### Prerequisites
- Python 3.x installed
- Required libraries: `SpeechRecognition`, `pyttsx3`, `pyaudio`

### Installation
```bash
git clone https://github.com/PhanNguyenThanhTung/PeeDee_assistant.git
cd PeeDee_assistant/PeeDee
python main.py
# Speak a command into your microphone
# PeeDee Assistant will process your speech and respond accordingly
```

## Demo
- [Demo](./demo_PeeDee/)

## Future Improvements
- Add more natural language understanding for complex commands
- Connect to APIs (e.g., weather, calendar)
- Develop mobile or web interface for interaction
- Multi-language support

## Author
Nguyễn Hoàng Minh Quốc  
Phạm Mai Diệu Thảo  
Phan Nguyễn Thanh Tùng  
Phạm Quốc Trung  
Lê Bùi Xuân Quang  
Nguyễn Trí Thức


