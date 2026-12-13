# 🎥 AI Video Interview System

AI-powered recruitment platform that runs online video interviews with real-time speech analysis, emotion detection, automated candidate evaluation and AI-generated interview questions.

### ▶ [Try the live demo](https://rokesh-github.github.io/ai-video-interview-system/)

[![Live demo](https://img.shields.io/badge/▶_Live_demo-runs_in_your_browser-6366f1?style=for-the-badge)](https://rokesh-github.github.io/ai-video-interview-system/)

The live demo runs entirely in your browser: no server, no API key, and your video and voice never leave your device. Use Chrome or Edge and allow camera and microphone access.

## Features

- **Role-based interviews**: Java Backend, Full Stack, React Frontend and Generative AI Engineer, with fresher, intermediate and advanced levels.
- **AI interviewer**: each question is read aloud with text-to-speech, with a countdown timer per question.
- **Real-time speech-to-text**: your spoken answer is transcribed live (Web Speech API); typing is also supported.
- **Speech analysis**: word count, speaking pace (words per minute) and filler-word detection.
- **Emotion detection**: a face-expression neural network (face-api.js / TensorFlow.js) tracks neutral, happy, surprised, fearful, sad, angry and disgusted expressions from the webcam, plus face-on-camera time.
- **Automated evaluation**: every answer is scored on relevance (key-concept coverage), depth, communication and confidence, with instant feedback.
- **Interview report**: overall score and hiring verdict, strengths, areas to improve, per-question feedback with covered/missed concepts and a model answer, downloadable as JSON.

## How the scoring works

| Signal | How it is measured | Weight |
|---|---|---|
| Relevance | Coverage of the key concepts expected for the question | 50% |
| Depth | Answer length and detail (target 60–150 words) | 20% |
| Communication | Filler words and speaking pace (110–160 wpm ideal) | 15% |
| Confidence | Share of calm/positive expressions and time facing the camera | 15% |

## Tech stack

**Demo (this repo):** HTML5, CSS3, JavaScript, WebRTC (`getUserMedia`), Web Speech API, Speech Synthesis, face-api.js (TensorFlow.js), GitHub Pages.

**Full platform design:** Java, Spring Boot, Spring Security + JWT, MySQL, React.js, OpenAI / Gemini API for question generation and answer evaluation, Whisper API for transcription, OpenCV / TensorFlow for emotion analysis, WebRTC for video.

## Run locally

```bash
git clone https://github.com/rokesh-github/ai-video-interview-system.git
cd ai-video-interview-system
python -m http.server 8080   # or any static server
# open http://localhost:8080
```

Camera and microphone access require `localhost` or HTTPS.

## Author

**G V Rokesh Raj**, Full Stack Developer · [GitHub](https://github.com/rokesh-github) · [LinkedIn](https://linkedin.com/in/rokeshraj) · [Portfolio](https://rokesh-github.github.io/Resume_Portfolio)
