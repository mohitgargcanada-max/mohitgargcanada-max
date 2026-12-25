<div align="center">

<img src="./mohit.svg" width="100%" alt="Mohit Garg — AI Orchestrator">

### I build AI tools for research, business decisions and creative work.

[LinkedIn](https://www.linkedin.com/in/mohit-garg-488b589/)　·　Canada　·　[How I check AI](#how-i-check-ai)　·　[Projects](#public-projects)　·　[Web design](#web-design)　·　[Skills](#skills-and-tools)

</div>

<img src="./tiles/aurora-gateway.svg" width="100%" alt="Aurora Gateway — Private project for investment research across global markets">

**After an earnings report, what would make me change my mind about an investment?**

I’m building **Aurora Gateway** independently to revisit the reasons I invested and look for evidence that challenges them. [Here’s an example](#how-i-check-ai).

🔒 **Private** · About one million lines of Python, including tests, as of December 2026.

🟣 **In development** · I’ve had several exploratory discussions with potential collaborators in wealth management.

## ScaleQor

🟠 **[ScaleQor.com ↗](https://scaleqor.com/)** · Business owners can review and correct a profile built from their website, listings and customer reviews, then use it to explore leads and growth opportunities.

🟢 **Ready for a demo** · I’m adding features based on user feedback.

## How I check AI

I break a problem into steps and decide what evidence would convince me each step works. For higher-risk changes, I use Claude Code and Codex to review each other’s work. I check factual claims against the original sources.

**A company reports strong revenue growth and record earnings. Does that make it a better investment?**

In Aurora Gateway, I ask whether that growth translates into cash flow, whether margins are sustainable, how debt has changed and whether the financial evidence supports management’s explanation.

When building Aurora, I break complex questions into measurable parts, define the financial and business rules, coordinate multiple AI assistants and independently challenge their conclusions.

I use AI to accelerate research, explore alternative explanations and identify inconsistencies. Financial mathematics, investment principles and predefined trading rules guide my decisions.

## Public projects

<a href="https://github.com/mohitgargcanada-max/mohit-engineering-loop-public"><img src="./tiles/mel.svg" width="49%" alt="MEL — Plan, build &amp; verify, earlier public edition"></a> <a href="https://github.com/mohitgargcanada-max/crisp-public"><img src="./tiles/crisp.svg" width="49%" alt="CRISP — Project memory &amp; context, earlier public edition"></a>

<a href="https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu"><img src="./tiles/markdown.svg" width="49%" alt="MarkItDown GPU — Documents to Markdown"></a> <a href="https://github.com/mohitgargcanada-max/wcap-whisper"><img src="./tiles/wcap.svg" width="49%" alt="WCap Whisper — Screen recording &amp; text"></a>

<a href="https://github.com/mohitgargcanada-max/reelsmith"><img src="./tiles/reels.svg" width="49%" alt="Reelsmith — Voice cloning &amp; content creation"></a> <a href="https://github.com/mohitgargcanada-max/Dishcovery"><img src="./tiles/dish.svg" width="49%" alt="Dishcovery — Recipe discovery &amp; sharing"></a>

🔒 **MEL and CRISP** · The tiles link to earlier public editions. I develop the current versions privately.

[See the recording toolbar](#recording-toolbar) · [Watch a captioned product demo](#product-demo)

## AI orchestration

**Mohit Engineering Loop (MEL)** helps me plan, assign and review work across AI assistants. **CRISP** carries the decisions, evidence and open questions into the next session. Chase AI’s Claudex Loop inspired the cross-review approach.

[Earlier MEL validation record](https://github.com/mohitgargcanada-max/mohit-engineering-loop-public/blob/main/docs/VALIDATION.md)

<details>
<summary><strong>🟪 Memory, security and review tools</strong></summary>

| Tool | What it helps me do | Availability |
| --- | --- | --- |
| Skill Doctor | Check AI skills for issues and flag anything that still needs a human look. | 🔒 Private prototype |
| Review dashboard | See review and diagnostic reports together, including which checks are missing or out of date. | 🔒 Private prototype |
| Security Audit | Review what a skill can access and flag risks before I trust it with a project. | Planned capability |
| Cloud Orchestrator | Coordinate settings, updates, and backups across machines while preserving their different roles. | 🔒 Private repository |

CRISP brings together skills for managing context, coordinating agents, reviewing code, and evaluating AI outputs. I use RTK and Headroom to shorten tool output. Separate review steps help identify code issues and unsupported claims.

I keep three kinds of information separate so I can find a decision without searching an entire conversation.

| Component | Access | What I keep there |
| --- | --- | --- |
| **crisp-agentfiles** | 🔒 Private repository | The instructions, skills, and settings I use to set up Claude Code and Codex on a new machine. |
| **crisp-memory** | 🔒 Private repository | Project decisions, feedback, open tasks, and handoff notes that help the next session resume work. |
| **crisp-transcripts** | 🔒 Private encrypted archive | The original conversations, so I can revisit the reasoning behind a decision when the notes aren’t enough. |

</details>

## Web design

**[Makerz & Marvelz ↗](https://makerznmarvelz.ca/)** · E-commerce storefront

I designed this website for a Canadian gifting business. Some shoppers know the occasion but haven’t chosen a gift. Others need a custom order for an entire team. I gave each a clear starting point with occasion-based browsing, corporate gifting and custom bulk orders.

<a href="https://makerznmarvelz.ca/"><img src="./tiles/makerz-marvelz.png" width="100%" alt="Makerz and Marvelz storefront with occasion-based navigation, candle bouquets and corporate gifting"></a>

## Selected work

### 🟦 Documents and recordings

**[MarkItDown Dashboard](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard) · [GPU edition](https://github.com/mohitgargcanada-max/mohit-markitdown-dashboard-gpu)**  
I wanted a searchable library where charts and annotations still made sense. I built a dashboard around Microsoft’s MarkItDown to convert folders, read text in images and transcribe recordings. The GPU edition adds local chart reading and transcription on NVIDIA hardware.

<sub>Microsoft MarkItDown · Flask · PyMuPDF · Tesseract OCR · faster-whisper · FFmpeg · Ollama</sub>

<a name="recording-toolbar"></a>

**[WCap Whisper](https://github.com/mohitgargcanada-max/wcap-whisper)**  
A recording is more useful when you can find the moment you need. I built controls around Mārtiņš Možeiko’s Wcap so I can pause, resume, and save one video alongside a searchable, timestamped transcript.

[![WCap Whisper floating toolbar with recording, pause, stop, and folder controls](https://raw.githubusercontent.com/mohitgargcanada-max/wcap-whisper/main/docs/toolbar.png)](https://github.com/mohitgargcanada-max/wcap-whisper#record-a-meeting)

<sub>Windows · Python · Tkinter · PyAudioWPatch · faster-whisper · FFmpeg</sub>

### 🟧 Voice cloning and content creation

**[Reelsmith](https://github.com/mohitgargcanada-max/reelsmith)**  
I built this local voice cloning studio for Makerz & Marvelz. I can narrate scripts from a short voice sample, then combine the narration with product photos, clips and captions for Instagram Reels.

<sub>FastAPI · Uvicorn · Chatterbox · PyTorch · FFmpeg · OpenRouter</sub>

<a name="product-demo"></a>

### 🟨 Product walkthroughs

**[Brag Longer](https://github.com/mohitgargcanada-max/brag-longer)**  
I adapted Shunit Haviv Hakimi’s Brag workflow for longer product walkthroughs. It breaks a film into chapters so I can review the narration, captions, and screen recordings and revise one section at a time.

<a href="https://github.com/mohitgargcanada-max/brag-longer/releases/download/demo-v1/A-Clearer-Day-v1-captioned.mp4"><img src="https://raw.githubusercontent.com/mohitgargcanada-max/brag-longer/main/examples/a-clearer-day/poster.png" width="520" alt="A Clearer Day, a three-minute product walkthrough made with Brag Longer"></a>

**[A Clearer Day · Captioned demo (MP4, 3 min)](https://github.com/mohitgargcanada-max/brag-longer/releases/download/demo-v1/A-Clearer-Day-v1-captioned.mp4)** · [See how the film was made](https://github.com/mohitgargcanada-max/brag-longer/tree/main/examples/a-clearer-day)

<details>
<summary><strong>🟩 More projects and tools behind the demo</strong></summary>

I used a fictional task planner to demonstrate the full video workflow, from screen captures to a narrated walkthrough.

<sub>Python · Node.js · Playwright · Kokoro · FFmpeg · HTML · CSS</sub>

**[Investor Pitch Deck](https://github.com/mohitgargcanada-max/investor-pitch-deck)**  
I adapted an AI workflow to turn company materials into a short pitch and a detailed, editable presentation. It checks claims against sources, flags missing figures, and renders slides for visual review.

<sub>PowerPoint · PptxGenJS · python-pptx · Pillow · PyMuPDF · LibreOffice</sub>

### 🟩 Everyday apps and automation

**[Dishcovery](https://github.com/mohitgargcanada-max/Dishcovery)**  
Start with the ingredients you have, find recipes, and adapt them to dietary preferences. The app connects a recipe feed with user profiles, saved recipes, search, and AI suggestions.

<sub>React · Vite · Tailwind CSS · Zustand · TanStack Query · Supabase · Claude API · Netlify</sub>

**[Multi-Gmail MCP](https://github.com/mohitgargcanada-max/multi-gmail-mcp)**  
I wanted to ask Claude about a message without switching between inboxes. This local connector lets me choose an account, search its threads, and read a conversation. It requests read-only access.

<sub>JavaScript · Node.js · Model Context Protocol (MCP) · Gmail API · OAuth 2.0</sub>

</details>

## Skills and tools

![Claude Code](https://img.shields.io/badge/Claude_Code-B54C29?style=flat-square) ![Codex](https://img.shields.io/badge/Codex-16665D?style=flat-square) ![Python](https://img.shields.io/badge/Python-285D95?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-845900?style=flat-square) ![React](https://img.shields.io/badge/React-11677F?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-24734D?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-6946A4?style=flat-square)

**Applied AI** · Agent orchestration, context management, evaluation, document extraction, computer vision, speech recognition and Model Context Protocol (MCP).

<details>
<summary><strong>More tools and techniques across my projects</strong></summary>

- **Web apps** · JavaScript, TypeScript, React Router, Lucide, PostCSS, SQL, Supabase Auth, Storage, and Edge Functions.
- **Data and documents** · Markdown, JSON, CSV, Beautiful Soup, lxml, Requests, aiohttp, PyMuPDF4LLM, OpenDataLoader PDF, and scikit-image.
- **Media** · yt-dlp, FFprobe, TorchAudio, Hugging Face Hub, fal.ai, Unsplash, and speech recognition.
- **Automation** · Chrome extensions, GitHub Actions, scheduled publishing, Instagram Graph API, and local command-line tools.
- **Project maintenance** · Git branches and worktrees, backups, configuration syncing, project snapshots, and dashboards for tracking tests and reviews.

</details>

[Browse my public repositories →](https://github.com/mohitgargcanada-max?tab=repositories)
