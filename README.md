# BharatMED
BharatMED is a responsive, reliable healthcare access at the fingertips of elderly, tourists, newcomers, students, parents, health NGOs, and patients needing urgent care. Designed around an offline-first architecture, it lets users select a state and city through simple cascading dropdown menus backed by static data so they can locate nearby hospitals and navigate via dual-mode online and offline maps even without internet connectivity. To support high-stress and diverse real-world emergencies, BharatMED combines an AI symptom-analysis and appointment chatbot, a one-tap SOS ambulance tracker, a step-by-step first-aid guide with interactive quizzes, and a safe, private simulator for past medical records. It prioritizes inclusivity through multilingual support across major Indian and global languages, a voice-based audio chat feature for visually impaired users, and a high-contrast, large-font theme tailored for senior citizens. BharatMED embodies the idea that doctors are the heart of healing, and technology is the wings that allow that heart to soar beyond the limits of time and distance. 

## Tech Stack

| Layer | Technology | Role in MediMap |
| :--- | :--- | :--- |
| *Frontend & UI* | React, Vite, Tailwind CSS | Responsive web app, dashboards, and high-contrast / large-font accessibility theme for senior citizens |
| *PWA & Offline Support* | Vite PWA Plugin, Service Workers | Installable app experience and offline caching of core UI assets |
| *Offline Database* | IndexedDB (Dexie.js) | Local storage for static State/City hospital JSON datasets and first-aid guides |
| *Authentication* | Firebase Authentication (OAuth 2.0) | Google Sign-In, email/password login, session persistence, and protected routes |
| *Cloud Database* | Cloud Firestore (Firebase) | Stores user profiles, saved hospitals, preferences, past medical records, and reviews |
| *Backend & API* | Node.js + Express (or Python FastAPI) | Secure API gateway for AI chatbot prompts, ambulance SOS dispatch simulation, and sentiment analysis |
| *AI & Symptom Bot* | Gemini API | Conversational symptom triage, appointment assistance, and personalized hospital recommendations |
| *Maps & Routing* | Leaflet.js + OpenStreetMap | Interactive online maps, cached offline map tiles, hospital markers, and ambulance route tracking |
| *Multi-Language (i18n)* | ⁠ react-i18next ⁠ | Instant switching across major Indian and international languages |
| *Voice & Accessibility* | Web Speech API (STT & TTS) | Hands-free audio chat for visually impaired users |
| *First Aid & Quizzes* | React State + Local JSON | Offline-capable step-by-step emergency instructions and interactive quizzes |
| *Version Control & CI/CD* | Git, GitHub, GitHub Actions | Branch management (⁠ main ⁠, ⁠ develop ⁠, feature branches), PRs, and automated lint/build checks |
| *Hosting* | Vercel (Frontend), Render/Railway (Backend) | Free-tier cloud hosting with automatic deployments |


## SETUP

Setup coming soon!
