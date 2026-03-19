# Meeting Automation Stack — Revised Plan (v2)

## Context
- **ChatGPT**: Enterprise/Team (SharePoint connector available)
- **MacWhisper**: Pro (system audio, Global mode, watch folders)
- **OpenGranola**: Local repo — only added if manual workflow proves insufficient

## Design Principles
1. **Validate before automating** — try the manual workflow for 5-10 meetings first
2. **One tool per job** — no redundant transcription engines running simultaneously
3. **Minimize moving parts** — every script is a maintenance burden
4. **Use what you're paying for** — ChatGPT Enterprise web UI is included, don't pay for API on top

---

## The Workflow: What It Actually Looks Like

### Before the Meeting (2-3 minutes)

```
You receive a calendar invite for "Q3 Roadmap Review with Eng Leads"
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  Open "Meeting Copilot" Custom GPT  │
        │  in ChatGPT Enterprise              │
        └─────────────────────────────────────┘
                            │
         Paste: meeting title, attendees,
         agenda (copy from calendar invite)
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  GPT auto-searches SharePoint for:  │
        │  • Past roadmap decisions            │
        │  • Open items from last review       │
        │  • Relevant docs / specs             │
        │  • Known blockers per team           │
        └─────────────────────────────────────┘
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  Returns:                           │
        │  • 5-7 talking points               │
        │  • 3-4 questions to ask             │
        │  • Key context you'd otherwise miss │
        │  • Risks / landmines to watch for   │
        └─────────────────────────────────────┘
                            │
         Keep this ChatGPT tab open — you'll
         come back to it mid-meeting
```

**Your effort**: Copy-paste the calendar invite, read the briefing. ~2-3 min.

**What SharePoint connector searches**: It queries your connected SharePoint sites and OneDrive automatically based on keywords in your prompt. You don't construct queries — the GPT does it. It can surface docs, presentations, meeting notes, wiki pages, and list items.

**Limitation**: SharePoint connector only searches content you have access to. If the relevant docs are in a team site you're not a member of, it won't find them. Also, it searches by text relevance — it won't find context buried in spreadsheet cells or embedded images.

---

### Meeting Starts (30 seconds)

```
Meeting app opens (Zoom/Teams/Webex)
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  MacWhisper detects the meeting     │
        │  Shows notification: "Meeting       │
        │  Detected — Record?"                │
        └─────────────────────────────────────┘
                            │
                     Click "Record"
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  MacWhisper captures:               │
        │  • Your mic (what you say)          │
        │  • System audio (what they say)     │
        │  • Transcribes both in real-time    │
        │  • Visible in MacWhisper window     │
        └─────────────────────────────────────┘
```

**Your effort**: Click one button on the notification.

**Limitation**: Auto-detection is beta. It works by monitoring which apps are running, not by detecting actual audio. If you're on an uncommon app or using browser-based meetings on a non-supported browser, it may not detect. **Fallback**: Hit your Global mode shortcut (`⌃⌥T`) to manually start recording.

**Limitation**: MacWhisper's speaker attribution is unreliable — it often identifies more speakers than actually exist and misattributes lines. The transcript will be mostly accurate word-for-word but the "who said what" labels may be wrong. This matters for post-meeting action item extraction.

**Limitation**: System audio capture requires granting MacWhisper Screen Recording permission in macOS System Settings → Privacy & Security. First-time setup only, but if you skip this, you only get your side of the conversation.

---

### Mid-Meeting Check-In (~15-20 min mark, ~10 seconds)

```
You're 15-20 minutes in. Conversation has evolved.
You want updated talking points.
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  Hit ⌃⌥T (MacWhisper Global)       │
        │  → Transcript copies to clipboard   │
        └─────────────────────────────────────┘
                            │
                      Cmd+Tab to
                   ChatGPT browser tab
                   (already open from
                    pre-meeting prep)
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  Cmd+V → paste transcript           │
        │  Type: "update my talking points    │
        │  based on what's been discussed"    │
        │  → Enter                            │
        └─────────────────────────────────────┘
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  ChatGPT already has:               │
        │  • Your pre-meeting briefing        │
        │  • SharePoint context               │
        │  • Now: the live transcript         │
        │                                     │
        │  Returns:                           │
        │  • What's been resolved             │
        │  • What's still open                │
        │  • Adjusted talking points          │
        │  • Anything you should raise now    │
        └─────────────────────────────────────┘
```

**Your effort**: 3 keystrokes + paste + short prompt. ~10 seconds total. You can do this while someone else is talking.

**Key detail**: The ChatGPT conversation is *persistent* — it has your pre-meeting context, the SharePoint search results, AND now the live transcript all in the same thread. This is what makes it powerful. You're not starting from scratch.

**Limitation**: MacWhisper's "auto-copy to clipboard" on Global mode copies the *entire* transcript from the beginning. For a 20-minute meeting, this could be 2,000-4,000 words. ChatGPT Enterprise handles this fine (128k context), but if the meeting goes 60+ minutes the paste becomes very large. Not a dealbreaker — just slower.

**Limitation**: You can only do this when there's a natural pause or when someone else is talking. If you're the active speaker, you can't break away for 10 seconds. Plan for a moment when you're listening.

**Limitation**: No way to automate this step with MacWhisper today. There is no AppleScript support, no Shortcuts integration, no CLI. You cannot script "copy the current transcript and send it somewhere." The keyboard shortcut + paste is as fast as it gets without changing tools.

**Frequency**: You could do this multiple times (every 15-20 min), but realistically for a 30-min meeting you'd do it once. For a 60-min meeting, maybe 2-3 times.

---

### Meeting Ends (1-2 minutes)

```
Meeting ends. Stop MacWhisper recording.
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  MacWhisper has the full transcript  │
        │  Click Export → Copy to Clipboard   │
        │  (or auto-export to watch folder    │
        │  if configured)                     │
        └─────────────────────────────────────┘
                            │
                      Cmd+Tab to same
                    ChatGPT conversation
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  Paste full transcript + prompt:    │
        │  "Here's the complete transcript.   │
        │  Give me:                           │
        │  1. Executive summary (3-5 bullets) │
        │  2. Action items with owners        │
        │  3. Decisions made                  │
        │  4. Open questions / follow-ups     │
        │  5. What changed from our           │
        │     pre-meeting assumptions"        │
        └─────────────────────────────────────┘
                            │
                            ▼
        ┌─────────────────────────────────────┐
        │  GPT responds with structured       │
        │  meeting summary — ready to paste   │
        │  into Slack, email, or doc          │
        └─────────────────────────────────────┘
```

**Your effort**: Stop recording, paste transcript, paste prompt. ~1-2 min.

**Key advantage**: Because the GPT already has your pre-meeting context + SharePoint results, it can compare "what we expected to discuss" vs "what actually happened." This delta analysis is more useful than a raw summary.

**Limitation**: Speaker misattribution from MacWhisper means action item owners may be wrong in the summary. You'll need to review and correct the "who" on action items. The "what" will be accurate.

**Limitation**: ChatGPT Enterprise's SharePoint connector is read-only. The GPT cannot write the summary back to SharePoint or create tasks in Planner. You'll need to copy the output manually to wherever it needs to go.

---

## What Gets Built

### Deliverable 1: Meeting Copilot Custom GPT (System Prompt)

This is the only "code" deliverable that's strictly necessary:

```
Name: Meeting Copilot
Description: Pre-meeting briefing, mid-meeting coaching, post-meeting analysis

Capabilities:
  ✅ Web Browsing (for SharePoint connector)
  ✅ Code Interpreter (for structured data parsing)

Connected data sources:
  ✅ SharePoint / OneDrive (your org's sites)

System Prompt:
  [See below — this is what we build]
```

**System prompt requirements:**
- Accept meeting topic/attendees/agenda → search SharePoint → return briefing
- Accept mid-meeting transcript → compare with briefing → return updated talking points
- Accept full transcript → return structured summary with action items, decisions, follow-ups
- Always reference specific SharePoint documents when citing context
- Format output for easy copy-paste into Slack/email (markdown, bullet points)
- Track what was "expected" vs "actual" across the conversation

### Deliverable 2: MacWhisper Configuration Checklist

Step-by-step settings to configure once:
- Auto meeting detection (which apps)
- Global mode shortcut + auto-clipboard
- System audio permissions
- Export format preferences
- Watch folder (optional)

No code — just a documented setup sequence.

---

## Graduation Criteria: When to Add OpenGranola

After 5-10 meetings with the above workflow, evaluate:

| Signal | What it means | Action |
|--------|--------------|--------|
| The 10-second mid-meeting paste feels fine | The manual step isn't a real problem | **Stay with MacWhisper only** |
| You want mid-meeting intelligence without breaking flow | You need hands-free, automatic suggestions | **Add OpenGranola** |
| Speaker attribution errors are causing post-meeting problems | MacWhisper's speaker ID isn't good enough | **Add OpenGranola** (uses Parakeet with better diarization) |
| You want suggestions drawn from your own notes, not just SharePoint | Need a local knowledge base during the call | **Add OpenGranola** |
| Your meetings are often >60 min and pasting huge transcripts is unwieldy | Transcript size is a friction point | **Add OpenGranola** (live file can be chunked) |

### If You Add OpenGranola — What Changes

```
BEFORE (MacWhisper only):
  MacWhisper records + transcribes
  You manually paste into ChatGPT mid-meeting

AFTER (OpenGranola added):
  MacWhisper records (archival, polished export)
  OpenGranola transcribes + writes live file + shows auto-suggestions
  Mid-meeting intelligence is automatic (no paste needed)
  Post-meeting: use either transcript source
```

**Critical constraint**: You must choose ONE tool for system audio capture. MacWhisper and OpenGranola cannot both capture system audio simultaneously without an audio routing tool (BlackHole or Loopback, both free/cheap). Options:
1. MacWhisper captures system audio, OpenGranola captures mic only → OpenGranola only gets your side
2. OpenGranola captures both, MacWhisper captures mic only → reversed
3. Use BlackHole/Loopback to split system audio to both → works but adds setup complexity
4. Drop MacWhisper for recording, use OpenGranola for everything → simplest but you lose MacWhisper's polish

**Recommendation if graduating**: Option 4. OpenGranola's plain-text transcript is sufficient for post-meeting analysis. MacWhisper's main advantage (polished UI, export formats) becomes redundant if you're already getting structured JSONL + plain text from OpenGranola.

---

## Known Limitations of the Full Stack

### MacWhisper Limitations
| Limitation | Impact | Workaround |
|-----------|--------|------------|
| No AppleScript / Shortcuts / CLI | Cannot automate mid-meeting export | Manual keyboard shortcut is the only option |
| Speaker attribution unreliable | Action items may have wrong owners | Manual review required |
| Auto-meeting detection is beta | May miss some meetings | Use Global shortcut as fallback |
| Mac-only | Can't use on Windows/Linux | N/A for your setup |
| No live transcript file on disk | Can't script against the transcript | OpenGranola fills this gap if needed |
| Clipboard export is full transcript | Large paste for long meetings | Acceptable for <60 min meetings |

### ChatGPT Enterprise + SharePoint Limitations
| Limitation | Impact | Workaround |
|-----------|--------|------------|
| SharePoint connector is read-only | Can't write summaries back to SharePoint | Manual copy-paste |
| Only searches content you have access to | Misses docs in team sites you're not a member of | Request access to relevant sites |
| Text-based search only | Won't find context in spreadsheets, images, or diagrams | Reference these manually in your prompt |
| Custom GPTs can't be triggered by calendar events | No auto-briefing before meetings | Manual paste of calendar invite |
| 128k context window | Very long meetings (2+ hours) may exceed window | Summarize in chunks |
| No persistent memory across conversations | Each new chat starts fresh | Use same thread for pre → mid → post within one meeting |
| SharePoint indexing delay | Recently uploaded docs may not be searchable | Allow 10-15 min after upload |

### OpenGranola Limitations (if added later)
| Limitation | Impact | Workaround |
|-----------|--------|------------|
| Requires macOS 26+ (currently beta) | Can't use until macOS 26 ships | Wait for release or run beta |
| Build from source only | No polished installer, updates are manual | `git pull && swift build` |
| ~600MB model download on first run | Initial setup takes time + disk space | One-time cost |
| Apple Silicon only | No Intel Mac support | N/A if you have M-series |
| Suggestion cooldown is 90 seconds | Can't get rapid-fire suggestions | By design — prevents spam |
| KB relevance threshold is aggressive | May not surface suggestions for tangentially related topics | Lower threshold in config, accept more noise |
| Requires LLM provider config | Need OpenRouter API key or local Ollama | Ollama is free but uses more RAM |
| Audio routing conflict with MacWhisper | Can't both capture system audio | Use BlackHole, or pick one tool for system audio |
| No mobile/tablet companion | Only works on the Mac running the meeting | N/A |

### Workflow Limitations
| Limitation | Impact | Workaround |
|-----------|--------|------------|
| Pre-meeting requires manual trigger | You have to remember to brief before meetings | Set a calendar reminder 5 min before |
| Mid-meeting paste interrupts your attention | 10 seconds of focus away from the conversation | Do it while someone else is speaking |
| Post-meeting paste is manual | No auto-delivery of summary to Slack/email | Could add a Zapier step later |
| No recording consent automation | You must handle consent per your org's policy | Add a verbal note at meeting start |
| All intelligence is per-meeting | No cross-meeting trend analysis | Could build a script to aggregate JSONL sessions later |
| Dependent on meeting being on your Mac | Doesn't work for in-person or phone-only meetings | Use MacWhisper mic recording for in-person |

---

## Implementation Order

### Week 1: Core Setup (no code except the GPT prompt)
1. **Build the Meeting Copilot Custom GPT** — write and iterate the system prompt
2. **Configure MacWhisper Pro** — auto-detection, Global shortcut, system audio, auto-clipboard
3. **Test on your next meeting** — full workflow: pre-brief → record → mid-meeting paste → post-summary

### Weeks 2-3: Validate
4. **Use the workflow for 5-10 real meetings** across different meeting types:
   - 1:1s (short, two speakers)
   - Team standups (short, many speakers)
   - Strategy meetings (long, few speakers, lots of context)
   - External calls (customer/vendor, different dynamics)
5. **Track friction points**: Where does the workflow break? What's annoying? What's useless?
6. **Iterate the GPT prompt** based on what outputs are actually useful vs. noise

### Week 4+: Graduate if Needed
7. **Evaluate graduation criteria** (table above)
8. If graduating: Build OpenGranola, configure KB + LLM provider, resolve audio routing
9. If not graduating: You're done. The MacWhisper + Custom GPT stack is your final workflow.

---

## Cost

| Item | Cost | Notes |
|------|------|-------|
| MacWhisper Pro | Already purchased ($69 lifetime) | No ongoing cost |
| ChatGPT Enterprise | Already on org plan | No incremental cost |
| OpenAI API (if using bridge script) | ~$0.01-0.05 per meeting | Only if you build the bridge script |
| Voyage AI (if using OpenGranola KB) | Free tier: 200M tokens/month | Likely sufficient |
| Ollama (if going fully local) | Free | Uses ~4-8GB RAM |
| OpenRouter (if using OpenGranola suggestions) | ~$0.01-0.10 per meeting | Depends on model choice |
| BlackHole (audio routing) | Free | Only if running both MacWhisper + OpenGranola |
| **Total incremental cost** | **$0/meeting** (core workflow) | API costs only if adding OpenGranola |
