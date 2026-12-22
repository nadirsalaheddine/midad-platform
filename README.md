# Midad (مِـداد)

**Midad** is an AI-powered learning platform designed to help middle and high school students transform lesson text or up to 10 photos of notebook/textbook pages into structured, interactive study tools.

**Live Platform:** [midad-tools-platform.vercel.app](https://midad-tools-platform.vercel.app/)

## Key Features

- **Smart Mind Map Generator:** Upload up to 10 compressed lesson images (gallery or camera) or paste text directly to generate a color-coded mind map with highlighted key terms and PNG export.
- **Multilingual & STEM Friendly:** Summarizes lessons in their original language (Arabic RTL, French, or English) and formats Mathematics and Physics equations using clean Unicode symbols (`x²`, `√`, `Δ`, `÷`, `×`, `π`, `→`).
- **Contextual AI Tutor:** A compact floating assistant that activates only inside an active lesson (mind map, flashcards, or quiz), keeps conversation context without re-uploading images, prioritizes the original lesson content, and clearly distinguishes extra explanations.
- **Smart Flashcards:** Auto-generated 3D flip cards from the active lesson with progress tracking, shuffle, difficult-card tagging, and targeted review sessions.
- **Rubric-Based Self-Assessment Quiz:** Configurable quizzes (difficulty, coverage, style, 5–20 questions, additional notes) graded out of **20** using an explicit per-question rubric with detailed feedback and expected answers.
- **Dynamic Study Library:** Organizes saved lessons across **3 semesters** and curriculum subjects tailored to the student's level and stream (including **Law / القانون** for Management & Economics). Students explicitly choose the semester and subject when saving.
- **Installable PWA & Dark Mode:** Mobile-first iOS-inspired interface with full dark mode, local auto-save drafts, and home-screen installation via Web App Manifest and Service Worker.

## Architecture & Security

- **Frontend:** Single-page HTML, Tailwind CSS, Vanilla JavaScript, and `html2canvas` for PNG export.
- **Backend Proxy:** Vercel Serverless Function (`/api/summarize`) calling the Gemini API (`gemini-3.5-flash-lite`) so `GEMINI_API_KEY` stays strictly server-side and never appears in client code.
- **Data Privacy:** Student profiles, drafts, saved lessons, flashcards, tutor chats, and quiz results are stored locally in the browser (`localStorage`).

## Project Structure

```text
├── index.html          # Main application UI & client-side logic
├── api/
│   └── summarize.js    # Vercel serverless proxy for Gemini API
├── manifest.json       # PWA manifest
├── sw.js               # Service worker for installability
└── logo.png            # Platform logo & favicon
