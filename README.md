<div align="center">

<img src="./mohit.svg" width="100%" alt="Mohit Garg — Independent Builder">

### I build websites, apps, and automation tools with AI.

**[ScaleQor](#scaleqor)**　·　**[Aurora Gateway](#aurora-gateway)**　·　**[AI engineering](#ai-engineering)**　·　**[Public projects](#public-projects)**　·　**[Skills and tools](#skills-and-tools)**

</div>

I came to software from **operations, presales, and sales**. I like figuring out where people lose time and what would make their work easier. I build independently, using Claude Code and Codex to plan, write code, and test my ideas.

My projects range from helping business owners understand their online presence to turning product photos into [captioned videos](https://github.com/mohitgargcanada-max/reelsmith) and researching investments.

<a href="https://github.com/mohitgargcanada-max/mohit-engineering-loop-public"><img src="./tiles/mel.svg" width="49%" alt="MEL — Plan, build &amp; verify, earlier public edition"></a> <a href="https://github.com/mohitgargcanada-max/crisp-public"><img src="./tiles/crisp.svg" width="49%" alt="CRISP — Project memory &amp; context, earlier public edition"></a>

<a href="https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu"><img src="./tiles/markdown.svg" width="49%" alt="MarkItDown GPU — Documents to Markdown"></a> <a href="https://github.com/mohitgargcanada-max/wcap-whisper"><img src="./tiles/wcap.svg" width="49%" alt="WCap Whisper — Screen recording &amp; text"></a>

<a href="https://github.com/mohitgargcanada-max/reelsmith"><img src="./tiles/reels.svg" width="49%" alt="Reelsmith — Narrated product videos"></a> <a href="https://github.com/mohitgargcanada-max/Dishcovery"><img src="./tiles/dish.svg" width="49%" alt="Dishcovery — Recipe discovery &amp; sharing"></a>

🔒 **I develop the current versions of MEL and CRISP privately.** The public editions above show the original ideas and earlier implementations.

[See the recording toolbar](#recording-toolbar) · [View the CRISP diagram](#crisp-diagram) · [See the product demo](#product-demo)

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

I break a problem into steps and use AI to question my assumptions before I build. Then I try the first version in my own routine and see what still feels awkward.

## AI engineering

### 🟦 Mohit Engineering Loop (MEL)

When I build with AI, I want to be able to answer three questions a week later. **What did I ask for? What changed? How do I know it works?**

That’s the idea behind Mohit Engineering Loop. A small fix gets a focused test and review. For higher-risk work, Claude Code and Codex review each other’s plans and changes. I decide what counts as evidence for each requirement. Chase AI’s Claudex Loop inspired the cross-review approach.

**An example** · For [WCap Whisper](https://github.com/mohitgargcanada-max/wcap-whisper), a pause button is only part of the job. I want to check that the final video plays as one file, skips the break, and comes with a searchable transcript. Those are the checks I can define before writing any code.

[Earlier MEL validation record](https://github.com/mohitgargcanada-max/mohit-engineering-loop-public/blob/main/docs/VALIDATION.md) · [Earlier CRISP release](https://github.com/mohitgargcanada-max/crisp-public)

### 🟪 How the tools fit together

My goal is to keep the reasoning, the work, and the review connected across sessions. MEL defines what needs to be checked. CRISP keeps the decisions, test results, and open questions together so I can pick up the work in a fresh session. I’m developing the supporting tools separately so each can be useful on its own.

| Tool | What it helps me do | Availability |
| --- | --- | --- |
| **MEL** | Plan a change, assign the work, and check the evidence before accepting it. | 🔒 Current version private |
| **CRISP** | Keep the relevant context, shorten long logs, and carry forward decisions and open issues. | 🔒 Current version private |
| Skill Doctor | Check AI skills for issues and flag anything that still needs a human look. | 🔒 Private prototype |
| Engineering Dashboard | See review and diagnostic reports together, including which checks are missing or out of date. | 🔒 Private prototype |
| Security Audit | Review what a skill can access and flag risks before I trust it with a project. | Planned capability |
| Cloud Orchestrator | Coordinate settings, updates, and backups across machines while preserving their different roles. | 🔒 Private repository |

<details>
<summary><strong>Inside CRISP · skills, memory, and handoffs</strong></summary>

CRISP brings together skills for managing context, coordinating agents, reviewing code, and evaluating AI outputs. I use RTK and Headroom to shorten tool output. Separate review steps help identify code issues and unsupported claims.

I keep three kinds of information separate so I can find a decision without searching an entire conversation.

| Component | Access | What I keep there |
| --- | --- | --- |
| **crisp-agentfiles** | 🔒 Private repository | The instructions, skills, and settings I use to set up Claude Code and Codex on a new machine. |
| **crisp-memory** | 🔒 Private repository | Project decisions, feedback, open tasks, and handoff notes that help the next session resume work. |
| **crisp-transcripts** | 🔒 Private encrypted archive | The original conversations, so I can revisit the reasoning behind a decision when the notes aren’t enough. |

</details>

<a name="crisp-diagram"></a>
<details>
<summary><strong>View the early CRISP workflow diagram</strong></summary>

This diagram shows the Token Efficient Agent Kit, an earlier version of my work on memory and context management.

[![Early workflow connecting Claude Code, Codex, terminal output, and project memory](https://raw.githubusercontent.com/mohitgargcanada-max/crisp-public/main/engine/docs/automation-infographic.svg)](https://github.com/mohitgargcanada-max/crisp-public/blob/main/engine/docs/automation-infographic.svg)

</details>

## Public projects

These range from a small Gmail connector with read-only mail access to Dishcovery, a full web app with several backend functions. Most of my desktop tools run locally, including transcription and video rendering.

### 🟦 Documents and recordings

**[MarkItDown Dashboard](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard) · [GPU edition](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu)**  
The idea came from building a “second brain” for Aurora’s research. A chart with a note in the margin could carry the point of an entire report. The free tools I tried on GitHub extracted the text, but I still had to go back to the original to make sense of images, charts, and annotations.

I built a dashboard around Microsoft’s MarkItDown to process whole folders, preserve their structure, and transcribe recordings. It uses OCR for text in images and can call a vision model for difficult pages. The GPU edition adds local chart reading and transcription on NVIDIA hardware.

<sub>Microsoft MarkItDown · Flask · PyMuPDF · Tesseract OCR · faster-whisper · FFmpeg · Ollama</sub>

<a name="recording-toolbar"></a>

**[WCap Whisper](https://github.com/mohitgargcanada-max/wcap-whisper)**  
A recording is more useful when you can find the moment you need. I built controls around Mārtiņš Možeiko’s Wcap so I can pause, resume, and save one video alongside a searchable, timestamped transcript.

[![WCap Whisper floating toolbar with recording, pause, stop, and folder controls](https://raw.githubusercontent.com/mohitgargcanada-max/wcap-whisper/main/docs/toolbar.png)](https://github.com/mohitgargcanada-max/wcap-whisper#record-a-meeting)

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

<a name="product-demo"></a>

**[Brag Longer](https://github.com/mohitgargcanada-max/brag-longer)**  
I adapted Shunit Haviv Hakimi’s Brag workflow for longer product walkthroughs. It breaks a film into chapters so I can review the narration, captions, and screen recordings and revise one section at a time.

<a href="https://github.com/mohitgargcanada-max/brag-longer/releases/download/demo-v1/A-Clearer-Day-v1-captioned.mp4"><img src="https://raw.githubusercontent.com/mohitgargcanada-max/brag-longer/main/examples/a-clearer-day/poster.png" width="520" alt="A Clearer Day, a three-minute product walkthrough made with Brag Longer"></a>

**[A Clearer Day · Captioned demo (MP4, 3 min)](https://github.com/mohitgargcanada-max/brag-longer/releases/download/demo-v1/A-Clearer-Day-v1-captioned.mp4)** · [See how the film was made](https://github.com/mohitgargcanada-max/brag-longer/tree/main/examples/a-clearer-day)

I used a fictional task planner to demonstrate the full video workflow, from screen captures to a narrated walkthrough.

<sub>Python · Node.js · Playwright · Kokoro · FFmpeg · HTML · CSS</sub>

**[Investor Pitch Deck](https://github.com/mohitgargcanada-max/investor-pitch-deck)**  
I adapted an AI workflow to turn company materials into a short pitch and a detailed, editable presentation. It checks claims against sources, flags missing figures, and renders slides for visual review.

<sub>PowerPoint · PptxGenJS · python-pptx · Pillow · PyMuPDF · LibreOffice</sub>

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
