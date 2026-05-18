# n8n Workflows — Celso Marrima

Automated workflows built with [n8n](https://n8n.io) for job hunting, data aggregation and AI-powered document generation.

---

## Varedura de Vagas v4

**Intelligent Job Aggregation & AI Cover Letter Pipeline**

An end-to-end automated workflow that aggregates job listings from multiple sources, filters them by relevance, generates personalized cover letters using LLMs, converts them to PDF and delivers notifications in real time.

### Architecture

```
Schedule Trigger (hourly)
  → RSS Feed Sources (20+ feeds)
  → Split Out (one item per feed)
  → RSS Read (fetch listings)
  → HTML Cleanup (Code node)
  → IF Filter (Java/Spring Boot OR n8n/Automation)
      ✓ Match → Edit Fields (normalize data)
                → Supabase Check (deduplication)
                    → IF new job
                        → HTTP Request (fetch job page)
                        → Extract emails (Code node)
                        → Wait (rate limiting)
                        → Basic LLM Chain (generate cover letter)
                        → PDF Conversion (Gotenberg)
                        → Gmail Notification
                        → Supabase Insert (persist job)
      ✗ No match → discard
```

### Features

- **Multi-source aggregation** — 20+ RSS feeds from Remotive, We Work Remotely and others
- **Smart filtering** — matches Java/Spring Boot and n8n/Automation roles, excludes sales/support/non-technical titles
- **HTML cleanup** — strips tags, decodes entities, normalizes whitespace before LLM processing
- **Deduplication** — checks Supabase before processing to avoid duplicate applications
- **Email extraction** — scrapes company contact emails from job pages
- **AI cover letter generation** — LLM chain with structured prompt: job analysis → skill matching → 3-paragraph letter in the job's language (EN/PT/ES)
- **PDF export** — converts HTML cover letter to PDF via Gotenberg
- **Gmail delivery** — sends formatted email with cover letter and job link
- **Supabase persistence** — stores all processed jobs with status tracking

### Tech Stack

| Component | Technology |
|-----------|-----------|
| Workflow engine | n8n (self-hosted, Docker) |
| LLM | OpenAI GPT-4o mini / DeepSeek |
| PDF generation | Gotenberg (Chromium) |
| Database | Supabase (PostgreSQL) |
| Notification | Gmail |
| Trigger | Schedule (hourly) |

### RSS Sources

- `remotive.com` — software-development, devops, ai-ml, data, qa and more
- `weworkremotely.com` — programming, full-stack, back-end

### Filter Logic

**Included:**
- Java + (Spring Boot OR Spring) + (API OR REST OR backend)
- n8n + (automation OR workflow OR integration)

**Excluded:**
- Customer Success, Sales, Support, Account Manager roles

### Setup

> Credentials are not included in this repository. Configure them in your n8n instance before importing.

**Required credentials:**
- `OpenAI account` — GPT-4o mini API key
- `Gmail account` — OAuth2
- `Supabase account` — project URL + anon key
- Gotenberg running locally on port `3000`

**Import:**
1. Open your n8n instance
2. Go to **Workflows** → **Import from file**
3. Select `varedura-vagas-v4.json`
4. Reconnect credentials
5. Activate the workflow

### Notes

- Workflow runs hourly via Schedule Trigger
- Rate limiting via Wait node (3s between LLM calls)
- All HTTP errors are non-fatal (`neverError: true`) — pipeline continues on failed requests
- Cover letters are generated in the same language as the job posting (EN/PT/ES)

---

## Author

**Celso Marrima** — Backend Engineer & Automation Specialist  
[github.com/devmarrima](https://github.com/devmarrima) · [linkedin.com/in/marrimacelso](https://linkedin.com/in/marrimacelso)
