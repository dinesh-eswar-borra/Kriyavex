# Kriyavex — AI-powered B2B Lead Generation & Outreach Automation

A modular n8n portfolio project that discovers businesses, enriches public contact information, uses Gemini to propose automation opportunities, and prepares human-reviewed outreach and follow-ups.

**Status:** Functional V1 prototype, locally tested. Not intended for unattended production sending.

## Architecture

```mermaid
flowchart LR
  A[Manual trigger] --> B[Campaign configuration]
  B --> C[Lead Finder]
  C --> D[Contact Finder]
  D --> E[Project Hunter]
  E --> F[(Google Sheets)]
  F --> G{Human approval}
  G --> H[Email Outreach]
  H --> I[Gmail]
  I --> J[Reply Tracking]
  J --> F
  F --> K[Follow-up draft]
  K --> L{Human approval}
  L --> M[Follow-up Sender]
  M --> I
```

The master invokes only the first three processing workflows, sequentially. Outreach, reply tracking and follow-up workflows are separate; the diagram shows their logical relationship, not automatic execution links.

## Workflow modules

| Module | Responsibility |
|---|---|
| Master Workflow | Configure campaign and call discovery, enrichment and analysis |
| Lead Finder | Serper Places search, normalize results and deduplicate against Sheets |
| Contact Finder | Search for candidate websites, extract public emails, handle fetch failures |
| Project Hunter | Gemini business hypotheses, proposed solutions, preliminary scores and email drafts |
| Email Outreach | Send explicitly approved drafts and record Gmail identifiers |
| Reply Tracking | Match incoming sender and thread to sent leads |
| Follow-up | Check due dates and Gmail threads; prepare drafts for review |
| Follow-up Sender | Recheck original thread, send approved follow-up, record status |

## Technology stack

- n8n (self-hosted with Docker during development)
- JavaScript and n8n expressions
- Serper Places and Search APIs
- Google Gemini via n8n Basic LLM Chain
- Google Sheets and Gmail via OAuth 2.0

## Setup

See [setup instructions](docs/setup.md) and the [empty database template](docs/lead-database-template.csv). All eight exported workflows are under `workflows/`. Credentials and private instance references have been removed; configure your own before running.

## Test results and limitations

See [validation and limitations](docs/validation.md). The original workflows were individually tested locally, and the master completed a run against an existing database. The master test did not demonstrate a fresh lead flowing through every stage. The sanitized exports have been checked for JSON validity and connection references, but have not been re-imported or executed in n8n here.

## Responsible use

Review the accuracy and relevance of every draft; lead scores measure estimated automation suitability, not purchase intent. Use only permitted business contact data, respect opt-outs and applicable rules, and test with consenting recipients. Keep sending workflows manually controlled. Do not publish customer records or credentials.
