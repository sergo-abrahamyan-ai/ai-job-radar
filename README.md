# AI Job Radar

An n8n workflow that watches 8 job sources, scores every new post with AI and sends only the good matches to Telegram, with a draft message to edit.

I built it for my own job search. The candidate profile in this export is a template.

## How it works

```mermaid
flowchart LR
    A[Upwork alert emails] --> H
    B[Freelancer API] --> H
    C[n8n forum] --> H
    D[Working Nomads · RemoteOK<br/>We Work Remotely · Remotive] --> H
    E[Hacker News] --> H
    H[Filter and normalize] --> I[Only new jobs]
    I --> J[AI score 0-100]
    J --> K{Worth it?}
    K -- yes --> L[AI draft] --> M[Telegram card]
    K -- no --> N[Stop]
```

## Features

- Every source is turned into one shared format, so a new source needs only a fetch and a filter
- Cheap keyword and age filters run before the AI, and each run has a cap, to control cost
- Duplicates are removed across runs by job ID
- The model returns JSON: score, verdict, red flags, suggested bid, questions for the client
- If the scoring step fails, the job is still sent with a "check it yourself" note
- Job text is treated as data: the prompt tells the model to ignore instructions inside it
- **It never applies on its own.** A person reads, edits and sends every message

## Stack

`n8n` · `OpenAI` · `IMAP` · `RSS` · `REST APIs` · `Telegram Bot API`

## Setup

1. Import [`workflow/job-radar.json`](workflow/job-radar.json) into n8n.
2. Select your own credentials: IMAP, OpenAI, Telegram.
3. Replace `YOUR_TELEGRAM_CHAT_ID`.
4. Fill in the candidate profile in **Score Job** and the facts in **Write Proposal**.
5. Adjust the `GOOD` and `BAD` keyword lists in the filter nodes and publish.

## Limits

- Upwork is read from its own alert emails, not scraped, so alerts must be on
- Remotive asks for few API calls per day, so that branch runs every 6 hours
- AI scores are a first filter, not a decision

---

Made by **Sergo Abrahamyan**, AI Automation Engineer, Yerevan · [LinkedIn](https://www.linkedin.com/in/sergo-abrahamyan-2b6290432/) · [GitHub](https://github.com/sergo-abrahamyan-ai)
