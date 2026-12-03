# Privacy Policy — Accessible Voice Changer (Erişilebilir Ses Değiştirici)

**Last Updated:** December 2026  
**Developer:** Ali Ücel (`aliucel2011@gmail.com`)

## 1. Local-First Processing
**Accessible Voice Changer** is designed to process voice and audio **locally on your Windows computer** using your own CPU or NVIDIA GPU:
- **Real-time voice conversion** runs locally on your machine.
- **Audio separation (Demucs)** and **voice model training / fine-tuning** run locally on your machine.
- **Screen reader feedback** uses the local NVDA Controller Client directly on your device.

## 2. No Telemetry or Voice Data Collection
- The developer (**Ali Ücel**) does **not** collect, store, or transmit your microphone audio, converted voice output, or personal voice models to any central server.
- The application contains **no advertising SDKs** and **no hidden telemetry or analytics**.

## 3. User-Initiated Network Requests
Network connections occur **only** when you explicitly trigger an online feature:
- **Downloading optional voice models** from public repositories (e.g., HuggingFace).
- **Checking for application updates** via GitHub Releases (`github.com/ali-ucel/erisilebilir-ses-degistirici`).
- **Optional remote/tunnel server mode**, only if manually started and configured by you.

## 4. Local Storage
Settings (`settings.json`), downloaded models (`models/`), training outputs, and local diagnostic logs (`logs/`) are stored strictly in your local installation directory (`C:\VoiceChanger`) and remain under your full control.

## 5. Contact
If you have any privacy questions, please contact **aliucel2011@gmail.com**.
