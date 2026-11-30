# Event Check-in System — Frontend

React dashboard and phone-camera QR scanner for running check-in at university events. It pairs with a [Flask + PostgreSQL backend](https://github.com/sesha456/event-checkin-backend) that tracks attendance time and certificate eligibility.

**[Live demo →](https://event-checkin-frontend-chi.vercel.app)**

## Why

Paper sign-in sheets can't tell who stayed for a session and who signed in and left, and certificates of attendance depend on that difference. This app turns any phone into a door scanner and gives organizers a live view of the room.

## Features

- **QR scanner** (`/scanner`): uses the device camera through `html5-qrcode`. Each scan shows a color-coded result with an audio cue (checked in, checked out, already inside with the time left in the cooldown, or not found), so volunteers at the door can work without reading the screen.
- **Organizer dashboard:**
  - counts for registered, inside, checked out and not arrived
  - registration and volunteer list upload (CSV/XLSX)
  - searchable attendee table with manual check-in and check-out
  - walk-in registration form
- **Certificate exports** through the backend: all attendees, or only those eligible for a certificate (120+ minutes)

## How it works

```
Attendee QR ──► Scanner page ──► Flask API (/checkin) ──► PostgreSQL
                                     │
Organizer ──► Dashboard ◄── /stats, /attendees, /export_*
```

Check-in follows a state machine: first scan checks in, a scan after a 20-minute cooldown checks out, and later scans count as re-entry. Minutes add up across sessions.

## Tech stack

React 19 · Vite · React Router · html5-qrcode · deployed on Vercel

## Run locally

```bash
npm install
npm run dev
```

Point `src/services/api.js` at your backend URL.
