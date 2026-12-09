# AI Real-Time Emotions Analysis Console (UI)

![Console preview](docs/preview.png)

Front-end of a console for real-time emotion analysis during a conversation with an AI therapist. The page shows the user's live camera and microphone input next to panels with facial, voice and text emotion scores, personality and character profiles, and the AI therapist's communication model.

I built this front-end. Later an acquaintance connected it to voice and video emotion-recognition models. This repository contains the UI only: the camera and microphone streams are live, while the emotion scores, profiles and chat transcript are static sample values in the HTML.

**Live demo:** https://tkachukrr.github.io/emotion-analysis-console/ (the browser asks for camera and microphone access)

## Features

- **Live camera preview** via `navigator.mediaDevices.getUserMedia({ video: true })`.
- **Live voice waveform**: the microphone stream goes through the Web Audio API (`AnalyserNode`) and is drawn on a `<canvas>` with `requestAnimationFrame`.
- **Emotion panels** with progress bars: facial, voice and text state emotions, state emotions (median) and trait emotions.
- **Personality Profile** and **Character** panels.
- **Emotions & Traits Correlation** chart drawn on `<canvas>`.
- **Core / State Therapist AI Model** panels with Big Five traits.
- **Chat transcript** panel (text expressions).

## Tech stack

- HTML5, CSS3 (nested CSS, Google Fonts: Rubik)
- Vanilla JavaScript: MediaDevices API, Web Audio API, Canvas 2D

## Run locally

No build step. Serve the folder with any static server (camera and microphone need `localhost` or HTTPS):

```bash
npx serve .      # or: python3 -m http.server
```

Open the printed URL and allow camera and microphone access.

## License

[MIT](LICENSE)
