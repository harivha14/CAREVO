# CAREVO — Your Voice Companion

A mobile-first, interactive healthcare-support prototype inspired by ARYORA. The interface includes multilingual patient, caregiver, and demo-doctor views, a voice-friendly companion, medicine reminders, and visit records.

## Run locally

Requirements: Node.js 18 or newer.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Create a production build with `npm run build`.

## What works in this prototype

- Switch between Patient, Caregiver, and Doctor demo roles.
- Switch the interface between Telugu, Malayalam, Hindi, Tamil, Kannada, Marathi, Bengali, and English (some screens are translated; the companion includes Telugu and Malayalam welcome text).
- Add reminders, mark them as patient-reported, snooze for five minutes, and hear browser speech playback where supported.
- Try browser speech recognition in the companion (requires a supported browser and microphone permission), type messages, or use prompt chips and the breathing animation.
- Start a consent-gated consultation note and edit its transcript.
- Upload a prescription/photo/PDF demo file. Files are listed locally; no OCR or cloud upload is connected.
- Review caregiver schedule and shared demo doctor records.

## Demo data and privacy

This is a hackathon prototype, **not a medical device or production healthcare service**. It uses fictional sample data. Reminders and selected demo role are stored in the browser's local storage. Uploaded file names are shown for demonstration; files are not uploaded to a server. Consultation text is editable in the active page and is not sent to an AI service. No Supabase, authentication, hospital integration, real notifications, OCR, voice cloning, or audio recording is implemented. Browser speech features vary by device, browser, language, and network.

Reminder confirmations mean **patient-reported only** and are not proof that medicine was swallowed. Do not use prototype summaries as prescriptions or change treatment based on this demo. Verify all instructions with a clinician's written directions. Never enter real patient information into this public demo.

## Deploy

This is a standard Vite app and can be deployed to GitHub Pages or another static host. For GitHub Pages, configure the repository's Pages workflow to install dependencies, run `npm run build`, and publish the `dist` directory. This prototype needs no secret keys.
