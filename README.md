# YouTube Transcript App

A React app that **fetches the transcript of any YouTube video** and lets you read it, **download it as TXT or PDF**, or **listen to it** with the browser's text-to-speech.

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![MUI](https://img.shields.io/badge/MUI-007FFF?logo=mui&logoColor=white)
![jsPDF](https://img.shields.io/badge/jsPDF-export-red)
![Node.js](https://img.shields.io/badge/backend-Node.js_+_Express-339933?logo=nodedotjs&logoColor=white)

## Features

- Paste a YouTube URL and fetch its transcript.
- **Download** the transcript as `.txt` (FileSaver) or `.pdf` (jsPDF).
- **Listen:** play and stop the transcript with the Web Speech API (`SpeechSynthesis`).
- A clean Material UI interface.

## How it works

```mermaid
flowchart LR
  UI[React + MUI] -->|GET /transcript?videoUrl=...| API[Express API]
  API -->|youtube-transcript| YT[YouTube captions]
  UI -->|jsPDF / FileSaver| F[TXT / PDF download]
  UI -->|SpeechSynthesis| TTS[Audio]
```

The backend is a small Express service (using the `youtube-transcript` package) that lives in [`youtube-transcript-appyt`](https://github.com/ambuj90/youtube-transcript-appyt). In development, the frontend calls `/transcript` and Create React App's `proxy` (`http://localhost:5000` in `package.json`) forwards the request to the backend.

## Run locally

```bash
# 1. start the backend (from youtube-transcript-appyt/backend) on port 5000
# 2. then:
npm install
npm start            # http://localhost:3000
```

## Tech stack

React 19 · Material UI (MUI) · Axios · jsPDF · FileSaver · Web Speech API · Node.js / Express backend

---

Built by [Ambuj Sharma](https://ambujsharma.com) · [YouTube](https://www.youtube.com/@ambujsharma7642)
