# HisaabSaathi

A simple voice-first shop bookkeeping prototype for the Build for Bharat submission.

## Run
Open `index.html` in Google Chrome. Allow microphone access if prompted. If voice recognition is unavailable, use the typed-command fallback.

## Demo
1. Enter or speak: `Add 200 rupees udhaar for Rahul`
2. Click **Confirm and save**.
3. Enter: `Rahul paid 100 rupees`
4. Confirm the payment.
5. Ask: `Who has pending payments?`

## Features
- Voice input using browser speech recognition where supported.
- Spoken responses using browser text-to-speech.
- Confirmation before saving udhaar or payment entries.
- Customer balances, transaction count and recent activity.
- Browser-local storage; no backend or secret API keys needed.

## Limitations and privacy
This is a prototype, not a production accounting system. Speech recognition depends on browser/device support, language settings and background noise. Records are stored only in this browser on this device. Do not enter real customer financial information.
