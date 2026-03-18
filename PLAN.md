# Full Meeting Automation Stack — Implementation Plan

## Context
- **ChatGPT**: Enterprise/Team (SharePoint connector available)
- **MacWhisper**: Pro (system audio, Global mode, watch folders)
- **OpenGranola**: Local repo, macOS meeting assistant with live transcript files

## Goal
End-to-end automated meeting workflow: pre-meeting prep → live mid-meeting intelligence → post-meeting analysis. Minimize manual steps, especially the mid-meeting bottleneck.

---

## Phase 1: Pre-Meeting Intelligence (Custom GPT + SharePoint)

### Step 1.1 — Create "Meeting Copilot" Custom GPT
- Build a custom GPT in ChatGPT Enterprise with:
  - **SharePoint/OneDrive connector** enabled (searches your org's docs automatically)
  - **System prompt** that accepts a meeting topic/agenda and returns:
    - Key context from SharePoint (past decisions, relevant docs, open items)
    - Suggested talking points
    - Questions to ask
    - Known risks or blockers
- **Deliverable**: Custom GPT config + system prompt

### Step 1.2 — Pre-Meeting Trigger
- Before each meeting, paste the calendar invite / agenda into the Custom GPT
- It auto-searches SharePoint and returns a briefing
- *Future enhancement*: Zapier/Power Automate trigger from Outlook calendar → auto-sends agenda to GPT

---

## Phase 2: Live Transcription Setup

### Step 2.1 — MacWhisper Pro Configuration
- **Auto Meeting Detection**: Settings → Record Meetings → toggle on for Zoom/Teams/Webex
- **Global Mode**: Set keyboard shortcut (e.g., `⌃⌥T`) with:
  - "Auto-start recording" ON
  - "Auto-copy to clipboard" ON
  - "Always on top" ON
- **System Audio**: Enable system audio capture so both sides of the call are transcribed
- **Watch Folder** (optional): Configure `~/Documents/Transcripts/` as auto-transcribe folder

### Step 2.2 — OpenGranola as Live Transcript Source (Alternative/Complement)
OpenGranola writes a live plain-text transcript to `~/Documents/OpenGranola/YYYY-MM-DD_HH-mm.txt` as utterances are finalized. This file is available mid-meeting and can be read by scripts.

- Build and run OpenGranola from source (requires macOS 26+, Apple Silicon)
- Point its Knowledge Base at your most relevant notes folder
- It provides live suggestions during the call AND a scriptable transcript file

**Why both?** MacWhisper = polished recording + export. OpenGranola = live file on disk that can be scripted against for mid-meeting automation.

---

## Phase 3: Mid-Meeting Automation (The Key Gap)

This is where the real automation work happens. Two approaches, implement both:

### Step 3.1 — Manual Fast Path (MacWhisper, ~10 seconds)
Already described: keyboard shortcut → clipboard → paste into ChatGPT. This is the fallback.

### Step 3.2 — Automated Path (OpenGranola + Script Bridge)
Build a lightweight script that:
1. **Watches** the live OpenGranola transcript file (`~/Documents/OpenGranola/*.txt`)
2. **Detects** new content (tail the file, triggered every 2-3 minutes or on significant new content)
3. **Sends** the latest transcript chunk to ChatGPT via the API (or copies to clipboard + triggers a Shortcut)
4. **Receives** updated talking points / suggestions

#### Implementation: `scripts/mid-meeting-bridge.py`
```
- Use watchdog (file watcher) or simple polling on the transcript file
- Detect the most recent .txt file in ~/Documents/OpenGranola/
- Every N minutes (configurable, default 3), read new lines since last check
- If >50 words of new content:
  - Send to OpenAI API (GPT-4o) with the pre-meeting context
  - Display response in a floating notification or write to a sidecar file
  - Optionally copy key points to clipboard
```

#### Implementation: `scripts/mid-meeting-bridge.sh` (simpler alternative)
```
- Shell script using fswatch + curl to OpenAI API
- Lighter weight, fewer dependencies
```

### Step 3.3 — OpenGranola's Built-in Suggestion Engine
OpenGranola already has a 5-stage suggestion pipeline that:
- Detects questions, decisions, tensions, domain signals
- Searches your knowledge base for relevant context
- Surfaces suggestions with headline + coaching line + evidence

This runs automatically with zero manual intervention. Configure it with:
- An LLM provider (OpenRouter for cloud, Ollama for local)
- An embedding provider (Voyage AI or Ollama)
- Your knowledge base folder path

**This may already solve the mid-meeting problem** without needing the script bridge, if you point OpenGranola's KB at your most important meeting prep docs.

---

## Phase 4: Post-Meeting Analysis

### Step 4.1 — Auto-Export from MacWhisper
- Configure Watch Folder export format (txt + srt)
- After meeting ends, MacWhisper auto-exports the full transcript

### Step 4.2 — Post-Meeting Custom GPT Prompt
- Paste the full transcript into your "Meeting Copilot" GPT
- System prompt instructs it to produce:
  - Executive summary (3-5 bullets)
  - Action items with owners
  - Decisions made
  - Open questions / follow-ups
  - Updated SharePoint-sourced context (what changed vs. pre-meeting)

### Step 4.3 — Structured Session Log (OpenGranola)
OpenGranola also saves a JSONL session log at `~/.config/OpenGranola/sessions/` containing:
- Full transcript with timestamps
- All suggestions surfaced and their scores
- Conversation state snapshots (topic, tensions, goals)
- KB hits and relevance scores

Build a post-processing script (`scripts/post-meeting-summary.py`) that:
- Reads the JSONL session file
- Extracts key moments (high-scoring suggestions, detected decisions/tensions)
- Formats a structured summary
- Optionally sends to ChatGPT API for final polish

---

## Phase 5: Integration & Polish

### Step 5.1 — Unified Launch Script
Create `scripts/start-meeting.sh` that:
1. Opens MacWhisper in recording mode
2. Launches OpenGranola
3. Starts the mid-meeting bridge script
4. Opens the "Meeting Copilot" GPT in browser

### Step 5.2 — macOS Shortcut / Raycast Extension
Wrap the launch script in a macOS Shortcut or Raycast command so you can trigger the entire stack with one keystroke.

### Step 5.3 — Knowledge Base Sync
- Point OpenGranola's KB at a folder that syncs with your SharePoint/OneDrive
- This way both pre-meeting (ChatGPT) and mid-meeting (OpenGranola) draw from the same source of truth

---

## What Gets Built (Code Deliverables)

| # | Deliverable | Type | Priority |
|---|------------|------|----------|
| 1 | Meeting Copilot system prompt | GPT config | High |
| 2 | `scripts/mid-meeting-bridge.py` | Python script | High |
| 3 | `scripts/post-meeting-summary.py` | Python script | Medium |
| 4 | `scripts/start-meeting.sh` | Shell script | Medium |
| 5 | MacWhisper config checklist | Documentation | High |
| 6 | OpenGranola KB + provider setup guide | Documentation | Medium |

## Dependencies & Requirements
- macOS 26+ with Apple Silicon (for OpenGranola)
- MacWhisper Pro (already have)
- ChatGPT Enterprise (already have)
- Python 3.11+ (for bridge scripts)
- OpenAI API key (for mid-meeting bridge) OR Ollama (for fully local)
- Optional: Voyage AI API key (for OpenGranola KB embeddings)
- Optional: Raycast (for unified launcher)

## Order of Implementation
1. **Phase 1** — Custom GPT (immediate value, no code needed beyond prompt)
2. **Phase 2.1** — MacWhisper config (15 min setup)
3. **Phase 3.1** — Manual fast path (ready immediately after Phase 2.1)
4. **Phase 2.2 + 3.3** — Build/run OpenGranola, configure its suggestion engine
5. **Phase 3.2** — Mid-meeting bridge script (automates the manual step)
6. **Phase 4** — Post-meeting scripts
7. **Phase 5** — Integration & polish
