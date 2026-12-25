# ScholarAI | Persona-Based AI Learning Assistant

ScholarAI is a multilingual educational chat application that adapts explanations and examples to a learner's chosen field or persona. It pairs model-generated text with optional illustrative images.

## Implemented features

- Persona and language selectors for context-aware educational explanations.
- Gemini-generated explanations with structured Markdown formatting and examples.
- Optional related educational image using Imagen 4.
- Browser-local chat history with new, select and delete session actions.

## Architecture

React + TypeScript + Vite. `App.tsx` coordinates session state; `components/` implements chat, selectors and history; `services/geminiService.ts` builds persona/language prompts and calls Gemini 2.5 Flash and Imagen. `constants.tsx` supplies supported persona/language definitions.

## Run locally

```sh
git clone https://github.com/RaghuSasidhar/ScholarAI.git
cd ScholarAI
npm install
```

Create `.env.local` with `GEMINI_API_KEY=your_development_key`, then run:

```sh
npm run dev
# Optional: npm run build
```

## Current limitations

This repository uses direct model generation; it does not contain document retrieval, a vector database, source citations or a RAG evaluation pipeline. Chat history is stored locally in the browser; that is not account-level sync. Answers and illustrations can be inaccurate. Model access and API quotas are required, and a server-side key proxy is needed for a public deployment.
