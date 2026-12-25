<div align="center">

<img src="./mohit.svg" width="100%" alt="Mohit Garg — Independent Builder">

### I build websites, apps, and automation tools with AI.

**[ScaleQor](#scaleqor)**　·　**[Aurora Gateway](#aurora-gateway)**　·　**[Public projects](#public-projects)**　·　**[AI engineering](#ai-engineering)**　·　**[Skills and tools](#skills-and-tools)**

</div>

I came to software from **operations, presales, and sales**. I like figuring out where people lose time and what would make their work easier. I build independently, using Claude Code and Codex to plan, write code, and test my ideas.

My projects range from helping business owners understand their online presence to turning product photos into [captioned videos](https://github.com/mohitgargcanada-max/reelsmith) and researching investments.

## ScaleQor

🟠 **Business growth** · [Visit ScaleQor.com ↗](https://scaleqor.com/)

I built ScaleQor.com around a question from my presales days. *How well do we understand a business before we recommend anything?*

ScaleQor brings together information from a company’s website, listings, and customer reviews. The owner can correct the business profile before using it to explore leads and growth opportunities.

> 🟢 **Ready for a demo.** I’m adding features based on requests and feedback from users.

## Aurora Gateway

🔒 **Private project** · Investment research

I’m building Aurora Gateway independently to help me revisit my investment decisions after each earnings report. I look for evidence that could challenge my original thinking.

**Engineering scale** · By December 11, 2026, Aurora had grown to nearly a million lines across source and test files, with thousands of commits in its history.

**Investment approach** · I use quantitative analysis, investment principles, and predefined trading rules to evaluate an idea. AI supports the research. I make the investment decisions.

> 🟣 **In development.** I’ve had several rounds of exploratory discussions with potential collaborators in wealth management.

## My process

I came to software development without a coding background. Sales taught me to listen for what someone is trying to do. Presales taught me to ask what a useful solution would look like. Operations taught me to walk through the work and see where people lose time.

I break the problem into simple steps, then use AI to question my assumptions and plan the first version. I decide how I’ll test it before we start writing code. Once it works, I try it in my own routine and see what still feels awkward.

## Public projects

These range from a small Gmail connector with read-only mail access to Dishcovery, a full web app with several backend functions. Most of my desktop tools run locally, including transcription and video rendering.

### 🟦 Documents and recordings

**[MarkItDown Dashboard](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard) · [GPU edition](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu)**  
The idea came from building a “second brain” for Aurora’s research. A chart with a note in the margin could carry the point of an entire report. The free tools I tried on GitHub extracted the text, but I still had to go back to the original to make sense of images, charts, and annotations.

I built a dashboard around Microsoft’s MarkItDown to process whole folders, preserve their structure, and transcribe recordings. It uses OCR for text in images and can call a vision model for difficult pages. The GPU edition adds local chart reading and transcription on NVIDIA hardware.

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

## AI engineering

Working independently with Claude Code and Codex raised three practical questions. How do I pick up where I left off, check the work, and keep my setup consistent across machines?

### 🟪 CRISP

**[Public edition](https://github.com/mohitgargcanada-max/crisp-public) · 🔒 Private development repository**

I built CRISP to cut down the time I spent repeating instructions and rereading long command logs. It trims tool output and helps me carry decisions, unresolved bugs, and next steps into a new session.

I keep three kinds of information separate so I can find a decision without searching an entire conversation.

| Component | Access | What I keep there |
| --- | --- | --- |
| **crisp-agentfiles** | 🔒 Private repository | The instructions, skills, and settings I use to set up Claude Code and Codex on a new machine. |
| **crisp-memory** | 🔒 Private repository | Project decisions, feedback, open tasks, and handoff notes that help the next session resume work. |
| **crisp-transcripts** | 🔒 Private encrypted archive | The original conversations, so I can revisit the reasoning behind a decision when the notes aren’t enough. |

<sub>Claude Code · Codex · Node.js · Python · PowerShell · RTK · Headroom</sub>

### 🟦 Mohit Engineering Loop (MEL)

**[Public edition](https://github.com/mohitgargcanada-max/mohit-engineering-loop-public) · 🔒 Private development repository**

I wanted a way to check AI-generated code against what I’d actually asked for. MEL gives small fixes a focused test and review. For higher-risk changes, I use one assistant to review the other’s plan and implementation, with evidence for each requirement. Chase AI’s Claudex Loop inspired the cross-review approach.

<sub>Python · Git · GitHub CLI · Claude Code · Codex · automated testing</sub>

### 🟩 Cloud Orchestrator

🔒 **Private repository** · `cloud-orchestrator`

When I switch machines, I want the same tools and project context without overwriting settings that belong on one machine. I built Cloud Orchestrator to compare setups, coordinate updates and backups, and keep development, staging, and production roles separate.

## Skills and tools

![Claude Code](https://img.shields.io/badge/Claude_Code-B54C29?style=flat-square) ![Codex](https://img.shields.io/badge/Codex-16665D?style=flat-square) ![Python](https://img.shields.io/badge/Python-285D95?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-845900?style=flat-square) ![React](https://img.shields.io/badge/React-11677F?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-24734D?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-6946A4?style=flat-square)

**Web and product development** · Designing customer journeys, building interfaces, connecting services, and automating repetitive work.

**Working with people** · Customer discovery, requirements gathering, workflow mapping, and documentation.

**Building with AI** · Breaking down tasks, writing instructions for AI assistants, connecting APIs, testing edge cases, reviewing changes, and documenting handoffs.

**Investment research** · Quantitative analysis, earnings reviews, peer comparisons, and testing investment assumptions.

<details>
<summary><strong>More tools and techniques across my projects</strong></summary>

- **Web apps** · JavaScript, TypeScript, React Router, Lucide, PostCSS, SQL, Supabase Auth, Storage, and Edge Functions.
- **Data and documents** · Markdown, JSON, CSV, Beautiful Soup, lxml, Requests, aiohttp, PyMuPDF4LLM, OpenDataLoader PDF, and scikit-image.
- **Media** · yt-dlp, FFprobe, TorchAudio, Hugging Face Hub, fal.ai, Unsplash, and speech recognition.
- **Automation** · Chrome extensions, GitHub Actions, scheduled publishing, Instagram Graph API, and local command-line tools.
- **Project maintenance** · Git branches and worktrees, backups, configuration syncing, project snapshots, and dashboards for tracking tests and reviews.

</details>

[Browse my public repositories →](https://github.com/mohitgargcanada-max?tab=repositories)
