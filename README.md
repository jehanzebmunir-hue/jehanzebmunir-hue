# Muhammad Jehanzeb Munir

Software & Product Engineer at [PulseStack AI](https://pulsestack.ai) · BSc Computer Science student at Western University

I build clinical AI tools for Canadian physicians. I'm the sole developer of the **AuraChart** mobile app, a React Native / Expo AI medical scribe for iOS and Android, now in beta with physician testers.

---

### What I've built

**AuraChart mobile: AI medical scribe** (React Native · Expo · TypeScript)
- Built the app from scratch: 240+ commits and 218 Jest test cases
- Multi-session recording with an Android foreground service and iOS LINEARPCM capture; resumable 16 MB chunk uploads to Google Cloud Storage that recover mid-session
- Deepgram transcription and streaming Vertex AI / Gemini notes across 14 specialties, plus billing codes, referral letters and medication suggestions
- PHIPA-aligned: on-device AES-256-CBC encryption, idle session lock, screen-capture prevention, Canadian-hosted backend
- Backend PRs in FastAPI + pytest: Sign in with Apple, account deletion, client error reporting, hashed user IDs in logs

The AuraChart platform (Chrome extension + mobile) generates about 4,800 AI clinical notes a month, with a 99.6% success rate (Dec 2026).

**AuraQ: real-time clinic patient flow** (Django · MongoDB · Redis · React · Vite)
- Backend: WebSockets via Django Channels, transactional visit and room state machines, device pairing, nightly PHI purge
- Frontend: clinic state machine with undo, exam-room and kiosk screens, offline banner, 59 Vitest tests

**pulsestack.ai:** full redesign, 30+ pages on the brand palette, Google Ads tracking on all 33 pages

> The PulseStack repositories are private. I'm happy to walk through the code in an interview.

---

### Stack

**Mobile** · React Native · Expo · Flutter · iOS & Android
**Frontend** · TypeScript · React · Vite
**Backend** · FastAPI · Django · Node.js · Python
**AI / Cloud** · Vertex AI / Gemini · Deepgram · Google Cloud (Cloud Run, GCS)
**Data** · MongoDB · PostgreSQL · Redis · Firebase · Supabase
**Testing** · Jest · Vitest · pytest

---

📫 mjmunir123@hotmail.com · [LinkedIn](https://linkedin.com/in/muhammad--jehanzeb-munir)
