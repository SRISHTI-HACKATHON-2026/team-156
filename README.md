# EcoVoice Admin Dashboard

A single-page admin dashboard and simulator for `EcoVoice`, a community resource reporting system built to support feature-phone users. The app showcases an IVR and voice reporting experience, real-time eco score calculations, SMS/voice nudge simulations, and a report log.

## What this project includes

- **Admin portal UI** with dark-themed dashboard, metrics, and visuals
- **IVR simulator** for keypad-based reporting and severity selection
- **Voice input simulation** using browser speech recognition
- **Eco score engine** with live score calculator and zone scoring
- **SMS and nudge templates** for daily outreach and behaviour feedback
- **Report log** with severity sorting and resolve actions
- **Mock backend workflows** including Google Sheets row simulation and endpoint descriptions

## Key features

- `Eco Score` dashboard for real-time community tracking
- `Category` reporting for water, electricity, and garbage issues
- Interactive `IVR keypad` and `voice command` workflow
- `Severity` handling: minor, moderate, emergency
- `Report log` with pending/resolved state toggles
- `SMS` and `voice nudge` simulations for zone leaders
- `Architecture` and tech stack presentation built into the page

## Usage

1. Open `ecovoice_full (1).html` in a browser.
2. Sign in with:
   - Username: `usha`
   - Password: `1234`
3. Explore dashboard tabs:
   - Dashboard
   - IVR Simulator
   - Backend Logic
   - SMS & Nudges
   - Architecture
   - Report Log
4. Use `Simulate Report` buttons to add fake reports and update the state.
5. In the IVR tab, use the keypad or voice input to simulate a new report.

## Notes

- The project is a front-end demo and does not include a real backend.
- Speech recognition requires a browser with Web Speech API support.
- The code is contained in a single HTML file with embedded CSS and JavaScript.

## File

- `ecovoice_full (1).html` — full application UI and logic

## Recommended browser

- Chrome or Chromium-based browser for best support of speech recognition and chart rendering.
