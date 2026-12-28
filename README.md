# Handstand-Checker (CaliXAi Form Check)

Real-time calisthenics form-checking web app built for the Smart India Hackathon (SIH), powered by **MediaPipe Pose**, a modular biomechanical rules engine, and optional AI coaching feedback.

## Contributors
- **Project Lead / Original Owner:** [@karansingh0035](https://github.com/karansingh0035)
- **Major Contributor (~30–40%):** Aryan Mishra ([@Aryyy-codes](https://github.com/Aryyy-codes))

> *Note:* This repository is preserved as Aryan's portfolio copy and is not separately hosted.

## Features
- Real-time webcam pose tracking using **MediaPipe Pose** (@mediapipe/pose@0.5.1675469404).
- Modular analysis engine under engine/ (arbitration, primitives, progression, rules, segmentation, smoothing).
- **21 calisthenics skill modules** under skills/ (Handstand, HSPU, 90° Hold, Planche, Front/Back Lever, Muscle-Up, L-Sit/V-Sit, Pull-Up, Push-Up, Squat, and more).
- Optional serverless AI coaching endpoint at POST /api/coaching-advice (Vercel serverless function using **Gemini 2.5 Flash** with per-IP rate limiting).

## Project Structure
``text
├── index.html             # App UI
├── style.css              # Styling
├── app.js                 # Pose capture & UI loop
├── engine/                # Pose arbitration & rules engine (7 modules)
├── skills/                # 21 skill checkers + pose-utils.js
├── api/coaching-advice.js # Vercel serverless proxy for Gemini coaching
├── bg.jpg.jpg, *.svg      # UI assets
└── video.mp4              # Demo / reference media
``

## Local Setup & Environment Variables
- Open index.html with a local HTTP server (e.g. VS Code Live Server or 
px serve .).
- If deploying to Vercel with AI coaching enabled, set the environment variable:
  - GEMINI_API_KEY — Gemini API key used by pi/coaching-advice.js.