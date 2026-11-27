# Visthra — Multimodal AI Perception & Voice Module (Phase 1)

**Visthra** is a modular, real-time robotics software stack that serves as the perception and conversational "brain" for our team's autonomous rover. 

In **Phase 1**, this standalone Python system runs on a host PC to validate computer vision, gesture tracking, speech interaction, and multimodal LLM reasoning independently before serial integration with the physical Arduino-based drivetrain.

---

## Key Features

* **Real-Time Face Detection & Recognition:** Uses OpenCV's **YuNet** detector and **SFace** cosine-similarity embeddings with multi-frame temporal confirmation (`NameConfirmer`) to prevent false positives and greet known users by name. Supports live voice-triggered face enrollment (`"my name is <Name>"`) or CLI enrollment (`python robot.py <Name>`).
* **Hand Landmark & Gesture Tracking:** Powered by **MediaPipe Tasks (`HandLandmarker`)** to track two hands simultaneously, count raised fingers, recognize static gestures (`thumbs up`, `two`, `rock`), and detect dynamic waving motions over a sliding time window.
* **Non-Blocking Barge-In Voice Pipeline:** Combines `SpeechRecognition` with background audio chunking (`watch_for_stop`) so users can interrupt the robot mid-sentence simply by saying `"stop"`, without freezing the main OpenCV video loop.
* **Dual-Layer Speech Synthesis:** Uses **Edge-TTS** (`en-IN-PrabhatNeural`) with `pygame` for natural neural voice output, automatically falling back to offline **pyttsx3** synthesis if internet connectivity drops.
* **Hybrid Local + Cloud Reasoning (Gemini API):**
  * **Local Deterministic Fast-Path:** Handles time-critical and offline commands locally—including safe AST-based math evaluation (`solve_math`), time/date queries, photo capture, and system actions—with zero API latency.
  * **Multimodal Gemini Integration:** Routes open-ended conversational queries and camera-inspection prompts (e.g., *"what am I holding?"*, *"read this"*) to **`gemini-3.1-flash-lite`** in background threads, attaching a single un-mirrored JPEG frame only when visual context is explicitly requested.

---

## Tech Stack

* **Language:** Python 3.11+
* **Computer Vision:** OpenCV (`opencv-contrib-python`), YuNet, SFace, MediaPipe (`HandLandmarker`), NumPy
* **AI & NLP:** Google GenAI SDK (`google-genai` / Gemini API), Python `ast` safe math parser
* **Audio & Speech:** `SpeechRecognition`, `PyAudio`, `edge-tts`, `pygame`, `pyttsx3`

---

## System Architecture & Roadmap

```text
[ Webcam / ESP32-CAM ] ──► OpenCV + YuNet/SFace (Face ID) ──┐
                       └──► MediaPipe (Hand Landmarks)  ────┼──► [ Main State Loop ]
                                                            │           │
[ Microphone ] ──────────► SpeechRecognition (Threaded) ────┘           ├──► Local Fast-Path (Math / Commands)
                                                                        ├──► Gemini API (Multimodal Q&A)
                                                                        ├──► Edge-TTS / pyttsx3 (Audio Out)
                                                                        └──► [Phase 2] PySerial ──► Arduino Uno Base
```

* **Phase 1 (Current):** Standalone perception, gesture tracking, and multimodal voice assistant validated on PC.
* **Phase 2 (In Progress):** Bridging this Python inference loop over **PySerial** to our team's 4-wheel differential rover base (Arduino Uno + L298N H-bridge motor driver) and streaming live video from an **ESP32-CAM**.

---

## Setup & Installation

### 1. Install Dependencies
Python 3.11 is recommended.
```bash
pip install opencv-contrib-python mediapipe numpy pyttsx3 SpeechRecognition pyaudio google-genai edge-tts pygame
```
*(Note: On first launch, `robot.py` automatically downloads the required YuNet, SFace, and MediaPipe `.task` model weights into the project directory.)*

### 2. Configure Your Gemini API Key
Set your API key as an environment variable before running (never hardcode keys in source files):

**Windows (PowerShell):**
```powershell
$env:GEMINI_API_KEY="your_api_key_here"
```

**Linux / macOS:**
```bash
export GEMINI_API_KEY="your_api_key_here"
```

### 3. Run the System
```bash
# Start the main vision and voice assistant
python robot.py

# Enroll a new face directly from the command line
python robot.py Viknesh

# Preview installed offline system voices
python robot.py --voices
```

---

## Controls & Voice Commands

* **Keyboard Shortcuts** *(focus the camera window first)*:
  * `s` — Interrupt/stop current speech immediately
  * `q` — Quit the application cleanly
* **Sample Voice Prompts** *(wake word is optional)*:
  * *"My name is [Name]"* / *"Who am I?"*
  * *"How many fingers?"*
  * *"What am I holding?"* / *"Read this"* *(triggers single-frame Gemini vision analysis)*
  * *"What is 25 multiplied by 14?"*
  * *"Take a photo"* / *"Open YouTube"* / *"Stop"* / *"Bye"*
* **Terminal Input:** You can also type any question directly into the terminal and press `Enter` if testing in a noisy environment.

---

## Team Credits

* **AI, Computer Vision & Voice Pipeline:** Viknesh
* **Hardware Chassis, Power Distribution & Arduino Drivetrain:** Manoj, Ajay, Applebot, and Velmurugan *(RMK Engineering College)*