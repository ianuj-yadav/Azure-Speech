# 🎙️ SpeechPulse · Azure AI Speech Studio (Project 4)

[![Azure Cognitive Services](https://img.shields.io/badge/Azure%20AI-Speech%20Services-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/en-us/products/ai-services/ai-speech)
[![Speech SDK](https://img.shields.io/badge/Microsoft-Speech%20SDK%20v1.41-38bdf8?style=for-the-badge&logo=javascript&logoColor=black)](https://www.npmjs.com/package/microsoft-cognitiveservices-speech-sdk)
[![Node.js & Express](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

**SpeechPulse** is a state-of-the-art AI voice intelligence studio built for the Microsoft Azure AI Cloud Bootcamp. It showcases two powerful pillars of natural language audio processing:
1. **Real-Time Speech-to-Text (STT)**: Ultra-low latency continuous transcription with live hypothesis streaming and automatic punctuation.
2. **Neural Text-to-Speech (TTS)**: Lifelike audio synthesis using Azure's advanced neural voices, featuring custom SSML prosody tuning (speaking rate & voice pitch).

---

## 🌟 Key Features & Architectural Highlights

### 🛡️ Phase 1: Secure Cloud Infrastructure & Credentials Management
- **Security Best Practices**: Never hardcode API keys in client-side HTML or JavaScript files.
- **`.env` Configuration**: Stores your Azure Subscription Key (`AZURE_SPEECH_KEY`) and Region (`AZURE_SPEECH_REGION`) securely on the backend server.
- **Secure Backend Proxy Mode (`localhost:3000`)**: The Node.js Express server automatically serves credentials and provides proxy endpoints so browser inspection never exposes your secrets!

### ⚙️ Phase 2: Project Initialization & SDK Integration
- **Lightweight Node.js Environment**: Configured via `package.json` with Express, CORS, and Dotenv.
- **Official Microsoft Speech SDK**: Uses `microsoft-cognitiveservices-speech-sdk` both on the server and bundled in the client browser (`window.SpeechSDK`) for high-performance audio stream management.

### 🎙️ Phase 3: Real-Time Speech-to-Text (Continuous Transcription)
- **Automatic Microphone Permissions**: Uses `AudioConfig.fromDefaultMicrophoneInput()` to request browser microphone access seamlessly.
- **Two Recognition Modes**:
  - 🔄 **Continuous Stream** (`startContinuousRecognitionAsync`): Ideal for meetings, lectures, and ongoing dictation. Transcribes speech continuously until stopped.
  - ⚡ **Quick Dictation** (`recognizeOnceAsync`): Perfect for single-phrase commands or short voice notes.
- **Live Interim Hypothesis Streaming**: The DOM dynamically animates intermediate transcription results (`recognizing` event) in neon cyan italics before finalizing into permanent notes (`recognized` event).
- **Multilingual Recognition**: Support for English (US, UK, India), Hindi (हिंदी), Spanish, French, German, Japanese, and Chinese.
- **Interactive Equalizer Visualizer**: CSS & DOM animated frequency bars bounce in real time while microphone audio is being captured.

### 🔊 Phase 4: Neural Text-to-Speech (Voice Generation & SSML)
- **Realistic Neural Voice Gallery**: Choose from a rich library of Azure Neural Voices categorized by language and gender:
  - 🇺🇸 `en-US-AriaNeural` (Female · Friendly, Assistant)
  - 🇺🇸 `en-US-GuyNeural` (Male · Professional, Newscaster)
  - 🇮🇳 `en-IN-NeerjaNeural` (Female · Indian English/Hindi)
  - 🇮🇳 `en-IN-PrabhatNeural` (Male · Crisp Indian English)
  - 🇮🇳 `hi-IN-SwaraNeural` (Female · Pure Hindi)
  - 🇪🇸 `es-ES-ElviraNeural`, 🇫🇷 `fr-FR-DeniseNeural`, 🇩🇪 `de-DE-KatjaNeural`, 🇯🇵 `ja-JP-NanamiNeural`
- **SSML Prosody Studio**: Fine-tune voice output using interactive range sliders for **Speaking Rate** (`0.5x` to `2.0x`) and **Voice Pitch** (`-50%` to `+50%`).
- **Live SSML XML Inspector**: Toggle to inspect the exact Speech Synthesis Markup Language (`<speak>`, `<voice>`, `<prosody>`) XML payload generated under the hood!
- **Instant Preset Pills**: One-click loading for Technical Briefings, Medical Dictations, Customer Support Scripts, and Poetic Narrations.
- **Backend MP3 Export**: Download synthesized audio files directly via the server proxy endpoint (`/api/synthesize`).

---

## 🚀 Quickstart & Setup Instructions

### 1. Prerequisites
- **Node.js** (v16 or higher recommended)
- An active **Azure Cognitive Services Speech Service** resource (the free `F0` tier works perfectly).

### 2. Configure Environment Variables
Create or verify the `.env` file in the root directory (`a:\Projects\Azure-Speech\.env`):
```env
# Azure AI Speech Service Credentials
AZURE_SPEECH_KEY=your_azure_speech_subscription_key_here
AZURE_SPEECH_REGION=centralindia
PORT=3000
```

### 3. Install Dependencies
Install the required packages and the Azure Speech SDK:
```bash
npm install
```

### 4. Launch the Secure Backend Server
Start the Express server:
```bash
npm start
# or
node server.js
```

### 5. Open SpeechPulse Studio
Navigate your browser to:
👉 **http://localhost:3000**

---

## 🖥️ Studio Workflow Guide

1. **Check Connection Status**: Look at the top-right navbar pill. When green (`SECURE BACKEND PROXY`), your `.env` credentials have been automatically loaded!
2. **Test Speech-to-Text**:
   - Select your recognition language (e.g., *English US* or *Hindi*).
   - Click **🔴 Start Live Recording**. Allow microphone access when prompted by the browser.
   - Speak naturally! Watch the equalizer wave bars animate and observe live interim hypothesis text appearing in real time.
   - Click **🚀 Send to Voice Generator ➡️** to instantly transfer your transcribed notes over to the synthesizer!
3. **Test Text-to-Speech**:
   - Select a Neural Voice model from the dropdown gallery.
   - Adjust the **Speaking Rate** and **Voice Pitch** sliders.
   - Click **🔍 Inspect SSML XML** to see how Azure structures the prosody tags.
   - Click **🔊 Synthesize & Speak Now** to hear the neural voice play through your speakers!
   - Click **💾 Download MP3 Audio** to save the synthesized voice note to your machine.

---

## 📊 Real-Time Natural Language Analytics Telemetry

As you speak or transcribe, the bottom dashboard automatically computes:
- **Word & Character Count**: Instant textual metrics.
- **Speaking Duration**: Live session timer.
- **Estimated Speech Rate (WPM)**: Calculates Words Per Minute and categorizes speech cadence (e.g., Normal vs. Fast Pace).
- **Detected Vocal Tone**: Analyzes vocabulary sentiment to indicate Positive, Urgent, or Technical tones.
- **Extracted Key Topics**: Dynamically tags high-value keywords (e.g., `#Azure`, `#Speech`, `#Cardiology`, `#Latency`, `#AI`).

---

## 🔒 Security Note for GitHub Releases
Always verify that `.env` is listed in your `.gitignore` file before running `git push`. A sample `.env.example` file is provided for repository collaborators.

---
*Built with ❤️ for the Azure AI Cloud Bootcamp · Project 3 · Speech Intelligence*
