<h1 align="center">PromptForge</h1>

<p align="center">
  <b>Turn a rough idea into a professional AI prompt, laid out the way each AI's makers recommend.</b><br>
  Created by <b>walkingcorpse</b>
</p>

<p align="center">
  <a href="https://github.com/walkingcorpses/PromptForge/releases/latest"><b>⬇ Download the latest release</b></a>
</p>

<p align="center">
  <img src="screenshots/chatgpt.png" alt="PromptForge turning a cover letter idea into a ChatGPT prompt" width="80%">
</p>

---

Type what you want in plain words, pick the AI you will paste into, press **Generate**, then **Copy**.
PromptForge gives you a clean, structured prompt with a role, context, clear requirements and an output format,
and marks anything it cannot know as a `[placeholder]` for you to fill in.

**Fully offline.** No internet, no account, no API key, nothing to install. One tiny 35 KB `.exe`.

## 11 AIs, each in its own style

| Kind | AIs | What you get |
|------|-----|--------------|
| Text | ChatGPT, Microsoft Copilot | Outcome-first Markdown: Goal, Role, Context, Requirements, Output format |
| Text | Claude | Each part in its own XML tag (`<context>`, `<task>`, `<requirements>`, `<output_format>`) |
| Text | Gemini | Persona, Task, Context, Format, plus explicit constraints |
| Text | Grok | Plain and direct, context up front |
| Text | DeepSeek | Everything in one message, no examples, no "think step by step" (as DeepSeek advises for R1) |
| Text | Perplexity | Short, search-friendly, one focused question |
| Image | Midjourney | One line: subject, details, style, lighting, then `--ar` / `--style raw` / `--stylize` |
| Image | FLUX / Stable Diffusion | A natural sentence: subject first, then action, style and setting |
| Image | ChatGPT Images (GPT Image) | Subject + intended use, composition, aspect ratio, what must stay exact |
| Music | Suno | A **Style** box and a **Lyrics** box with `[Verse]` / `[Chorus]` / `[Bridge]` tags |

<p align="center">
  <img src="screenshots/claude.png" width="49%">
  <img src="screenshots/midjourney.png" width="49%">
  <img src="screenshots/suno.png" width="49%">
  <img src="screenshots/gemini.png" width="49%">
</p>

## Features

- **Task auto-detect**: spots whether your idea is code, writing, analysis, research, business or learning,
  and picks a fitting expert role and checklist. You can also choose the task yourself.
- **Options that fit the AI**: Task, Tone and Length for text AIs; Style and Aspect ratio for image AIs;
  Genre and Mood for Suno.
- **Never makes things up**: details you did not give become `[placeholders]`, so the AI asks or you fill them in.
- **Paste tips**: a hint under every prompt says where to paste it and what to set (for example Suno's Custom mode).
- **Keyboard friendly**: `Ctrl+Enter` generates, one click copies.

## Install

1. Download `PromptForge-<version>-win.zip` from [Releases](https://github.com/walkingcorpses/PromptForge/releases/latest).
2. Unzip it anywhere and run `PromptForge.exe`.
3. Windows may show "Windows protected your PC" because the exe is not code-signed:
   click **More info**, then **Run anyway**.

**Needs:** Windows 10 or 11 (it uses .NET Framework 4.8, which is already built into Windows).

## What's new

### 1.0.0
- First release: 11 AIs, task auto-detect, tone/length/style/aspect/genre/mood options, copy button, fully offline.
