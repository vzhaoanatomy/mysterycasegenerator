# Mystery Case Study Generator

A single-page web app that helps teachers create **progressive, mystery-diagnosis case studies** for a 12th-grade Honors Anatomy & Physiology course. Students act like clinical investigators: they receive clues one part at a time, discuss evidence, revise hypotheses, interpret data, and explain the underlying anatomy and physiology before the diagnosis is revealed.

> For classroom education only. This tool does not provide real medical advice.

## Live app

Once GitHub Pages finishes deploying, the app is live at:

**https://vzhaoanatomy.github.io/mysterycasegenerator/**

## Run locally

No build step and no backend required.

- Double-click `index.html`, or
- Serve the folder: `python3 -m http.server 8000` then open `http://localhost:8000`.

The app loads pre-populated with a built-in **Cyanide poisoning** sample.

## What it generates

Four outputs, organized as tabs:

1. **Student Case** — Parts I-V; the diagnosis stays hidden until the final reveal.
2. **Teacher Guide** — overview, per-part answer key, reasoning pathway, vocabulary, misconceptions, differentiation, pacing, and an exit ticket.
3. **Reveal Mode** — projector-friendly, one clue card at a time with a progress indicator, Pause & Discuss / Current Hypothesis prompts, and hidden teacher notes.
4. **Collaboration Mode** — format-aware student roles, an editable Evidence Board, a Hypothesis Tracker, and discussion prompts.

## Teacher inputs

Disease/condition (free text), body system, difficulty (Introductory/Standard/Challenge), class format (Individual/Small group/Whole class), and case length (20-minute/Full-class).

## Connecting a real AI API later

The whole engine flows through one function, `generateCase(form)`, with a clearly marked **AI HOOK BOUNDARY**. Build a prompt from `form`, request JSON, and parse it into the same shape (`meta`, `parts`, `teacherGuide`, `collaboration`, `exitTicket`). No other part of the app needs to change.

## Tech

React 18 + Babel (via CDN) in one self-contained `index.html`. Local component state; `localStorage` for saved cases.
