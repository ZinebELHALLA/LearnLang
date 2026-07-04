# LearnLang 📱

LearnLang is a full-stack language learning platform that helps users improve their vocabulary, grammar, spelling, and pronunciation through interactive lessons and AI-assisted speech evaluation.

The platform consists of a React Native mobile application, a Node.js/Express backend, a React-based administration dashboard, and a dedicated Python speech recognition service for pronunciation and spelling assessment.

> **Note:** LearnLang is one of several mobile applications I have developed. Other projects include **VoiceLearn** (a native Android implementation built with Kotlin), **CamApp**, and **PharmaciesFinder**.

---

# Features

- User authentication
- Language lessons
- Vocabulary learning
- Grammar exercises
- Pronunciation practice
- Spelling exercises
- Speech recognition
- Pronunciation evaluation
- Learning history
- User progress tracking
- Administrator dashboard
- Content management

---

# Architecture

```
                    React Admin Dashboard
                            │
                            │
                    Node.js + Express API
                            │
          ┌─────────────────┴──────────────────┐
          │                                    │
          │                                    │
 React Native Mobile App          Python Speech Service
                                         │
                                         │
                           Google Speech Recognition
```

---

# Tech Stack

## Mobile

- React Native
- JavaScript
- React Navigation

## Backend

- Node.js
- Express.js
- REST APIs

## AI Speech Processing

- Python
- SpeechRecognition
- Google Speech Recognition API
- difflib (SequenceMatcher)
- JSON communication

## Admin Dashboard

- React
- Vite

## Tools

- Git
- GitHub

---

# AI-Powered Pronunciation & Spelling Evaluation

One of the core features of LearnLang is its speech evaluation system.

When a user records their voice, the mobile application sends the audio to the Node.js backend, which delegates speech processing to a dedicated Python service.

The Python service:

- Converts speech into text using the **SpeechRecognition** library.
- Uses **Google Speech Recognition API** for multilingual speech transcription (English, French, and Arabic).
- Compares the recognized sentence with the expected sentence.
- Calculates a pronunciation similarity score using Python's **difflib.SequenceMatcher**.
- Performs word-by-word spelling evaluation.
- Returns structured JSON results including:
  - Pronunciation score
  - Status
  - Recognized text
  - Expected text
  - Error handling

This modular architecture separates AI processing from the application logic, making the system easier to maintain and extend.

---

# Mobile Application

The React Native application allows users to:

- Register and log in
- Browse language lessons
- Complete vocabulary and grammar exercises
- Practice pronunciation
- Perform spelling exercises
- Receive pronunciation scores
- Track learning history

---

# Backend API

The backend is built with **Node.js** and **Express.js** and exposes REST APIs for both the mobile application and the administration dashboard.

Main functionalities include:

- Authentication
- User management
- Lesson management
- Articles
- Pronunciation exercises
- Spelling exercises
- Learning history
- Statistics
- AI speech evaluation integration

---

# Administration Dashboard

The web dashboard enables administrators to:

- Manage users
- Publish articles
- Create pronunciation exercises
- Create spelling exercises
- Manage learning content
- Monitor platform resources

# Other Mobile Projects

LearnLang is one of several mobile projects I have developed.

Other projects include:

- **VoiceLearn** — Native Android version developed with Kotlin, extending LearnLang with additional Android-specific features.
- **CamApp** — Android multimedia capture application with advanced camera and gallery management.
- **PharmaciesFinder** — Mobile and web application for pharmacy geolocation and search.

---

# Repository

If you would like to explore more of my work, feel free to visit my GitHub profile:

**GitHub:** https://github.com/ZinebELHALLA

---

## Author

**Zineb Elhalla**

State Engineer in Computer Science & Emerging Technologies
