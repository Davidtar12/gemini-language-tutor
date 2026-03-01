# gemini-language-tutor

AI language tutor: single-page Gemini-powered conversational English tutor — runs entirely in the browser, no backend.

## Files

| File | Description |
|------|-------------|
| `learnappgemini.html` | Main tutor app — conversational English practice with Gemini AI, vocabulary exercises, grammar correction |

## Usage

1. Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com)
2. Open `learnappgemini.html` in a browser
3. Enter your API key when prompted
4. Start chatting with your AI English tutor

No installation, no server, no npm — just open the file.

## Features

- Conversational practice with context-aware responses
- Grammar correction with explanations
- Vocabulary suggestions based on conversation
- Adjustable difficulty level

## Notes

- API key is stored in browser `localStorage` only — never sent anywhere except directly to Google's Gemini API.
- Free Gemini API tier: 15 requests/minute, 1 million tokens/day.

## Built with

HTML · JavaScript (vanilla) · Gemini API (google-generativeai)  
AI-assisted development (Claude, GitHub Copilot) — architecture, requirements, QA validation and debugging by me.
