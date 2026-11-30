# RakshaVoice 🛡️
### Your Voice-First Personal Safety Companion

RakshaVoice is a voice-first personal safety application designed to help women in India access emergency assistance more easily. Instead of navigating multiple screens or typing during an unsafe situation, users can activate safety mode through voice commands or a manual control.

The application aims to connect users with their trusted contacts, share location information, and support emergency communication even when internet connectivity is limited.

## 💡 The Problem

Women travelling alone, returning home late, or navigating unfamiliar places may face situations where accessing their phone and manually contacting someone is difficult.

Traditional safety applications often require users to unlock their phones, open an application, and press an SOS button.

**RakshaVoice aims to make emergency assistance simpler through voice-first interaction.**

## ✨ Key Features

- **Voice-First Interaction:** Activate safety mode using voice commands, with touch controls as a fallback.
- **Emergency Sharing Preferences:** Choose whether to share location immediately, request confirmation, or require manual approval.
- **Trusted Contacts:** Add and manage people who can receive emergency alerts.
- **Location Sharing:** Obtain GPS coordinates and share location information with trusted contacts.
- **Offline-First Design:** Store available location information locally and synchronize updates when connectivity returns.
- **SMS Fallback:** Planned native Android SMS support for emergency alerts when mobile data is unavailable.
- **Live Location Tracking:** Planned location updates and map-based tracking for trusted contacts.
- **Journey Tracking:** Start a journey, set an expected arrival time, and confirm safe arrival.
- **Light and Dark Modes:** Switch between comfortable visual themes.
- **Multilingual Support:** Designed with English and Telugu interaction in mind.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Mobile application | React Native |
| Backend | Node.js, Express.js |
| Location services | GPS / Android Location Services |
| Local storage | AsyncStorage (starter), SQLite planned |
| Notifications | Firebase Cloud Messaging (planned) |
| Maps | Google Maps integration (planned) |
| Containerization | Docker, Docker Compose |
| Voice interaction | Speech recognition and text-to-speech integration (planned) |

## 🏗️ Project Structure

```text
RakshaVoice/
│
├── mobile/
│   ├── App.js
│   ├── app.json
│   ├── package.json
│   └── src/
│       ├── components/
│       ├── screens/
│       └── services/
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   └── server.js
│   ├── Dockerfile
│   └── package.json
│
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   ├── UX_AND_VISUAL_DESIGN.md
│   ├── ARCHITECTURE.md
│   ├── API_CONTRACT.md
│   ├── SAFETY_AND_PRIVACY.md
│   └── IMPLEMENTATION_ROADMAP.md
│
├── docker-compose.yml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS version)
- npm
- Android Studio / Android SDK
- Android emulator or physical Android device

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/RakshaVoice.git
cd RakshaVoice
```

### 2. Run the mobile application

```bash
cd mobile
npm install
npx expo start
```

Follow the Expo instructions to open the application on an emulator or compatible device.

### 3. Run the backend

Open another terminal:

```bash
cd backend
npm install
npm run dev
```

The backend health endpoint will be available at:

```text
http://localhost:4000/health
```

### 4. Run using Docker

Create a local `backend/.env` file using `.env.example`, then run:

```bash
docker compose up --build
```

## 📍 Offline Emergency Architecture

RakshaVoice is designed around an offline-first emergency workflow:

1. Safety mode is activated.
2. The device attempts to obtain its current GPS location.
3. Available coordinates and timestamps are stored locally.
4. The application attempts emergency notification through available communication channels.
5. When internet connectivity returns, queued location information can be synchronized.
6. Trusted contacts can view updated location information through a secure tracking interface.

**Important:** GPS positioning does not inherently require internet, but transmitting an alert does require an available communication channel. Direct SMS, background location and automatic synchronization require additional native Android implementation and testing.

## 🔐 Privacy and Safety

- Location sharing is intended for selected trusted contacts.
- Emergency sharing preferences are user-configurable.
- Location freshness and timestamps should be visible.
- Tracking links should be secure, session-specific and revocable.
- Sensitive location information should not be retained longer than necessary.

## 📌 Development Status

RakshaVoice is currently under active development.

| Feature | Status |
|---|---|
| Initial React Native scaffold | Completed |
| Basic navigation and screens | Completed |
| Light / Dark theme | Completed |
| Emergency preference selection | Initial implementation |
| Local trusted contacts | Initial implementation |
| Foreground location acquisition | Initial implementation |
| Voice recognition | Planned |
| English and Telugu voice support | Planned |
| Native automatic SMS | Planned |
| Background GPS tracking | Planned |
| Live trusted-contact map | Planned |
| Push notifications | Planned |
| Offline synchronization | Planned |

## 🎯 Vision

To make personal safety assistance more accessible through natural voice interaction, reliable location sharing, and connectivity-aware emergency communication.

**RakshaVoice — Speak. Connect. Stay Safer.**
<img width="1920" height="1080" alt="Screenshot (174)" src="https://github.com/user-attachments/assets/65e1da90-ac6b-47e5-bd93-c60f8dfc7ed8" />
<img width="1920" height="1080" alt="Screenshot (173)" src="https://github.com/user-attachments/assets/152f4be7-fd72-4620-89b4-6e0a06cb5902" />
<img width="1920" height="1080" alt="Screenshot (172)" src="https://github.com/user-attachments/assets/70b6fc5d-6556-41f3-8bf4-f097049d7919" />
<img width="1920" height="1080" alt="Screenshot (171)" src="https://github.com/user-attachments/assets/c27c340b-444d-4b79-b31a-9764abe086f8" />
