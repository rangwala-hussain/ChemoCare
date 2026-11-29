# ChemoCare

A web platform that supports cancer patients living with **"chemo brain"**, the memory,
focus and thinking problems that often follow chemotherapy. ChemoCare brings cognitive
training games, guided relaxation, symptom and medication tracking, trusted resources and an
AI assistant together in one place.

Developed as our **final-year undergraduate project** by a team of four.

> ⚠️ ChemoCare is an academic project and does not replace professional medical advice. The app
> shows a medical disclaimer to users, and in an emergency they should contact their doctor or
> emergency services.

---

## Features

| Area | What it does |
|------|--------------|
| **Cognitive games** | Nine brain-training games aimed at memory, attention and processing speed: Memory Match, Sequence Recall, Face–Name, Quick Tap, Color–Word, Reflex Master, Word Connections, Number Navigator and Strategic Islands |
| **Mind soothing** | Guided exercises (breathing, progressive relaxation, light stretching, hand massage, gentle swinging, water therapy, sunlight exposure) and calming activities (nature walks, calming music, aromatherapy, warm bath, warm beverage, colouring, cloud watching), with ambient sounds |
| **Symptom tracker** | Log common chemotherapy side effects such as fatigue, nausea, pain, headache, dizziness, chills, fever and appetite loss, and follow them over time |
| **Reminders** | Medication and appointment reminders with repeat schedules, delivered as browser notifications through a service worker |
| **AI assistant** | A chat assistant for side-effect management, nutrition, treatment schedules and emotional support, with voice input |
| **Virtual meeting** | A video-call room using the device's camera and microphone, with in-call chat |
| **Community** | A discussion space where patients and caregivers share experiences and tips |
| **Resource library** | Curated articles, research papers, books and support organisations on chemo brain |
| **FAQs** | Answers to common questions about chemo brain and using the platform |

## Tech stack

**Frontend**
- React 18 + TypeScript, built with Vite
- Tailwind CSS
- React Router
- Lucide / Feather / Iconify icons, canvas-confetti
- Web APIs: Notifications, Service Workers, MediaDevices (camera/mic), Web Speech API

**AI backend** ([`gilfoyle`](https://github.com/Suyashmkabra/gilfoyle), included as a submodule)
- Python, FastAPI
- Google Gemini via LangChain
- Retrieval-augmented generation (RAG) with a Chroma vector store and GPT4All embeddings
- Text emotion classification (Hugging Face Transformers, BERT)
- Facial emotion recognition (OpenCV + Keras CNN)
- Speech-to-text (Whisper / SpeechRecognition) and text-to-speech (pyttsx3)

## Project structure

```
ChemoCare/
├── public/              icons, ambient sounds, notification service worker
├── scripts/             audio generation helper
├── src/
│   ├── pages/           main pages (home, assistant, tracker, reminders, community, …)
│   │   ├── games/       cognitive training games
│   │   ├── exercises/   guided relaxation exercises
│   │   └── activities/  calming activities
│   ├── utils/           notification service, activity routes
│   └── types/
└── gilfoyle/            AI backend (submodule)
```

## Running locally

**Frontend**

```bash
git clone --recurse-submodules https://github.com/rangwala-hussain/ChemoCare.git
cd ChemoCare
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

**AI assistant (optional):** the assistant page calls a local API at `127.0.0.1:5137`.
To enable it, set up the backend in the `gilfoyle/` folder (see its README) and provide your own
Google Gemini API key in a `.env` file.

## Team

Built by a team of four, with everyone contributing equally:

- **Hussain Rangwala**: [@rangwala-hussain](https://github.com/rangwala-hussain)
- **Om Wadhwa**: [@omawadhwa](https://github.com/omawadhwa)
- **Suyash Kabra**: [@Suyashmkabra](https://github.com/Suyashmkabra)
- **Govind Dunani**

The project was originally developed in the team repository
[omawadhwa/ChemoCare](https://github.com/omawadhwa/ChemoCare); this repository keeps its full
commit history.
