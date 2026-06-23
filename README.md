# ARIA — Adaptive Reasoning Intelligence Assistant

A cross-platform mobile productivity app that unifies task management, AI-powered guidance, and focus tracking into a single, intelligent interface.

## Problem

Students and professionals juggle 5+ apps daily: task managers, reminders, timers, note-taking apps, and AI assistants. ARIA consolidates these into one cohesive platform with an AI layer that learns from user behavior and provides personalized, context-aware guidance.

## What It Does

- **AI Chat** — Conversational assistant using LLaMA 3.1-8B that remembers context and extracts actionable insights
- **Task Management** — Create, organize, and track tasks with AI-powered priority suggestions
- **Focus Sessions** — Pomodoro-style sessions with app-blocking to eliminate distractions
- **Voice I/O** — Text-to-speech and speech-to-text for hands-free interaction
- **Daily Briefing** — AI-generated summary of your tasks, habits, and insights each morning
- **Smart Reminders** — Context-aware notifications based on your behavior patterns
- **Real-time Sync** — Seamless multi-device synchronization

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Flutter 3.41 + Dart | Cross-platform mobile UI (Android tested) |
| **AI Engine** | Groq API + LLaMA 3.1-8B | Conversational AI with memory extraction |
| **Database** | Cloud Firestore (NoSQL) | Real-time task, chat, and session data |
| **Auth** | Firebase Auth | Email/password + JWT token management |
| **Voice** | flutter_tts + speech_to_text | TTS for briefings; STT for voice chat |
| **Local Storage** | SharedPreferences | Cache brief content, preferences, streaks |
| **Notifications** | flutter_local_notifications | Daily summaries, session reminders |
| **Automation** | n8n | Backend workflow automation & data pipeline optimization |
| **Deployment** | Firebase App Distribution | APK hosting and tester distribution |
| **Version Control** | GitHub | 2 active contributors |

## Key Features

### 🧠 Context-Aware AI
- Remembers conversation history and task context
- Extracts session insights and behavioral patterns
- Generates personalized suggestions based on user workflow

### 🎙️ Voice-First Interface
- Talk to your assistant hands-free
- Receive daily briefings via TTS
- Create tasks by speaking

### ⏱️ Deep Focus Mode
- Track focus sessions with activity logs
- Block distracting apps during sessions
- View focus streaks and analytics

### 📊 Behavioral Analytics
- Learn which times you're most productive
- Track task completion rates
- Identify recurring patterns and habits

## Project Structure

```
aria/
├── lib/
│   ├── models/          # Data models (Task, Session, Memory)
│   ├── services/        # Firebase, Groq API, voice services
│   ├── screens/         # UI pages (chat, tasks, dashboard)
│   ├── widgets/         # Reusable components
│   └── main.dart       # App entry point
├── assets/              # Icons, fonts, images
└── pubspec.yaml        # Dependencies
```

## Getting Started

### Prerequisites
- Flutter 3.41+
- Dart SDK
- Firebase project (Firestore + Auth)
- Groq API key (for LLaMA access)

### Installation

1. **Clone the repo:**
   ```bash
   git clone https://github.com/sadia500/ARIA.git
   cd ARIA
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Set up Firebase:**
   - Add your `google-services.json` to `android/app/`
   - Configure Firestore rules for real-time sync

4. **Add API keys:**
   - Create `lib/config/keys.dart` with your Groq API key
   - Add Firebase configuration

5. **Run the app:**
   ```bash
   flutter run
   ```

## Features in Development / Future Roadmap

- [ ] iOS support (currently Android-tested)
- [ ] Habit tracking with streaks
- [ ] Calendar integration
- [ ] Export analytics as PDF
- [ ] Offline-first sync
- [ ] Custom LLM fine-tuning on user data

## Architecture Highlights

**State Management:** Provider pattern for real-time UI updates
**Real-time Sync:** Firestore listeners for instant multi-device updates
**AI Integration:** Streaming responses from Groq API for low-latency chat
**Voice Processing:** Background isolation for STT accuracy during tasks

## Performance

- Average chat response time: ~800ms (Groq API)
- App cold start: <2s
- Real-time Firestore sync: <500ms latency
- APK size: ~150MB (includes TTS/STT models)

**Built as a semester project to explore modern mobile development with real-world AI integration.**
