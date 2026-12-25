<div align="center">

# Mohit Garg

**I build tools for the parts of my day that could be simpler.**

![Claude Code](https://img.shields.io/badge/Claude_Code-B54C29?style=flat-square) ![Codex](https://img.shields.io/badge/Codex-16665D?style=flat-square) ![Python](https://img.shields.io/badge/Python-285D95?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-845900?style=flat-square) ![React](https://img.shields.io/badge/React-11677F?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-24734D?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-6946A4?style=flat-square)

[My process](#my-process) · [Aurora Gateway](#aurora-gateway) · [Public projects](#public-projects) · [Skills and tools](#skills-and-tools)

</div>

I worked in **operations, presales, and sales** before I started building software. I came to this without a coding background or professional software development experience. I’m learning by building tools I can use, with help from Claude Code and Codex.

## My process

Sales taught me to listen for what someone is trying to do. Presales taught me to ask what a useful solution would look like. Operations taught me to walk through the work and see where people lose time.

I break the problem into simple steps, then use AI to question my assumptions and plan the first version. I decide how I’ll test it before we start writing code. Once it works, I try it in my own routine and see what still feels awkward.

## Aurora Gateway

🔒 **Private project** · Investment research

When I revisit a company after earnings, I want to see what changed, how its peers are doing, and which sources support the numbers. I’m building Aurora to bring those questions into one research workspace.

It connects market data, company profiles, earnings analysis, sector comparisons, and screening tools. A big part of the work is deciding what to do when data is missing, stale, or inconsistent across sources.

**Engineering scale** · A December 11, 2026 development snapshot includes close to a million lines across source and test files, with thousands of commits in its history.

<sub>Python · pandas · NumPy · Flask · Jinja2 · APIs · scheduled jobs · automated testing</sub>

## Public projects

These range from a small Gmail connector with read-only mail access to Dishcovery, a full web app with several backend functions. Most of my desktop tools run locally, including transcription and video rendering.

### 🟦 Documents and recordings

**[MarkItDown Dashboard](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard) · [GPU edition](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu)**  
I wanted to convert a whole folder of documents and recordings without uploading each file. The dashboard keeps the folder structure, extracts text from PDFs, and transcribes audio and video. The GPU edition adds local chart reading and transcription on NVIDIA hardware.

<sub>Microsoft MarkItDown · Flask · PyMuPDF · Tesseract OCR · faster-whisper · FFmpeg · Ollama</sub>

**[WCap Whisper](https://github.com/mohitgargcanada-max/wcap-whisper)**  
A recording is more useful when you can find the moment you need. I built controls around Mārtiņš Možeiko’s Wcap so I can pause, resume, and save one video alongside a searchable, timestamped transcript.

<sub>Windows · Python · Tkinter · PyAudioWPatch · faster-whisper · FFmpeg</sub>

### 🟩 Everyday apps and automation

**[Dishcovery](https://github.com/mohitgargcanada-max/Dishcovery)**  
Start with the ingredients you have, find recipes, and adapt them to dietary preferences. The app connects a recipe feed with user profiles, saved recipes, search, and AI suggestions.

<sub>React · Vite · Tailwind CSS · Zustand · TanStack Query · Supabase · Claude API · Netlify</sub>

**[Multi-Gmail MCP](https://github.com/mohitgargcanada-max/multi-gmail-mcp)**  
I wanted to ask Claude about a message without switching between inboxes. This local connector lets me choose an account, search its threads, and read a conversation. It requests read-only access.

<sub>JavaScript · Node.js · Model Context Protocol (MCP) · Gmail API · OAuth 2.0</sub>

### 🟪 Tools for building with AI

**[CRISP](https://github.com/mohitgargcanada-max/crisp-public)**  
Long coding sessions leave a lot to catch up on. CRISP combines tools that shorten command output with notes about decisions, bugs, and unfinished work. The next session can pick up from that record.

<sub>Claude Code · Codex · Node.js · Python · PowerShell · RTK · Headroom · Graphify</sub>

**[Mohit Engineering Loop](https://github.com/mohitgargcanada-max/mohit-engineering-loop-public)**  
How do I check a change when AI helped write it? I use one assistant to review another’s work against the plan. Inspired by Chase AI’s Claudex Loop, this workflow tracks who changed what, which checks ran, and what still needs review.

<sub>Python · Git · GitHub CLI · Claude Code · Codex · task tracking · cross-review</sub>

### 🟧 Creative tools and presentations

**[Reelsmith](https://github.com/mohitgargcanada-max/reelsmith)**  
For Makerz & Marvelz, I built a local studio that takes a script, product photos, and clips and turns them into a narrated vertical video with captions. A batch mode handles a folder of jobs with the same settings.

<sub>FastAPI · Uvicorn · Chatterbox · PyTorch · FFmpeg · OpenRouter</sub>

**[Brag Longer](https://github.com/mohitgargcanada-max/brag-longer)**  
I adapted Shunit Haviv Hakimi’s Brag workflow for longer product walkthroughs. It breaks a film into chapters so I can review the narration, captions, and screen recordings and revise one section at a time.

<sub>Python · Node.js · Playwright · Kokoro · FFmpeg · HTML · CSS</sub>

**[Investor Pitch Deck](https://github.com/mohitgargcanada-max/investor-pitch-deck)**  
I adapted an AI workflow to turn company materials into a short pitch and a detailed, editable presentation. It checks claims against sources, flags missing figures, and renders slides for visual review.

<sub>PowerPoint · PptxGenJS · python-pptx · Pillow · PyMuPDF · LibreOffice</sub>

## Skills and tools

**Working with people** · Customer discovery, requirements gathering, workflow mapping, and documentation.

**Building with AI** · Breaking down tasks, writing instructions for AI assistants, connecting APIs, testing edge cases, reviewing changes, and documenting handoffs.

<details>
<summary><strong>More tools and techniques across my projects</strong></summary>

- **Web apps** · JavaScript, TypeScript, React Router, Lucide, PostCSS, SQL, Supabase Auth, Storage, and Edge Functions.
- **Data and documents** · Markdown, JSON, CSV, Beautiful Soup, lxml, Requests, aiohttp, PyMuPDF4LLM, OpenDataLoader PDF, and scikit-image.
- **Media** · yt-dlp, FFprobe, TorchAudio, Hugging Face Hub, fal.ai, Unsplash, and speech recognition.
- **Automation** · Chrome extensions, GitHub Actions, scheduled publishing, Instagram Graph API, and local command-line tools.
- **Project maintenance** · Git branches and worktrees, backups, configuration syncing, project snapshots, and dashboards for tracking tests and reviews.

</details>

[Browse my public repositories →](https://github.com/mohitgargcanada-max?tab=repositories)
