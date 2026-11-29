<div align="center">

# KRIYAVEX

### AI-Powered B2B Lead Generation & Outreach Automation

**Discover businesses. Identify opportunities. Prepare meaningful outreach. Manage follow-ups.**

![Version](https://img.shields.io/badge/version-1.0-2563EB?style=flat-square)
![Status](https://img.shields.io/badge/status-functional%20prototype-16A34A?style=flat-square)
![Workflows](https://img.shields.io/badge/workflows-8-EA580C?style=flat-square)
![Human Review](https://img.shields.io/badge/outreach-human%20approved-7C3AED?style=flat-square)

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)

[Overview](#overview) · [Architecture](#system-architecture) · [Workflows](#workflow-modules) · [Setup](#getting-started) · [Testing](#testing-and-validation) · [Roadmap](#future-roadmap)

</div>

---

## Overview

Kriyavex is a modular AI-powered business development automation system designed to help automation agencies and service providers discover potential clients, organize public business information, identify relevant automation opportunities and prepare personalized outreach.

Instead of treating lead generation as a simple contact-list building exercise, Kriyavex connects business discovery with AI-assisted opportunity analysis and a structured communication lifecycle. It combines deterministic JavaScript logic, API integrations, generative AI and human review to reduce repetitive work while keeping important business decisions under human control.

The system was developed as a practical entrepreneurial and engineering project, using a locally hosted n8n environment. Real estate businesses in Hyderabad, India, were used as the initial development use case, but the discovery configuration supports other industries and locations.

> **Project status:** Functional V1 prototype, tested locally. The repository contains sanitized workflow templates rather than a live hosted service. It is not intended for unattended production outreach.

## Motivation and problem statement

Finding potential clients for an automation agency involves more than collecting email addresses. A useful prospecting process requires discovering suitable businesses, identifying relevant contact channels, understanding possible operational challenges, preparing thoughtful communications and tracking responses.

| Manual challenge | Kriyavex approach |
|---|---|
| Searching for businesses one at a time | Configurable business discovery through Serper |
| Repeated or inconsistent lead records | Lead identifiers and duplicate checks |
| Missing websites and contact information | Candidate website search and public email extraction |
| Generic, irrelevant sales messages | AI-assisted problem analysis and solution-focused drafts |
| Difficult prioritization | Preliminary automation suitability scoring |
| Scattered correspondence | Shared lead database and Gmail thread identifiers |
| Forgotten follow-ups | Due-date checks and follow-up draft preparation |
| Risk of incorrect or unwanted outreach | Explicit human approval before sending |

The objective is to automate repetitive preparation and recordkeeping, not to replace human judgment or guarantee customer acquisition.

## Key capabilities

- **Campaign-driven discovery:** Configure target industry, location and maximum retained results from a central workflow.
- **Contact enrichment:** Identify candidate business websites and extract publicly displayed email addresses using HTML processing and filtering.
- **AI opportunity analysis:** Generate plausible business problems, practical automation proposals, preliminary lead scores and personalized emails using Google Gemini.
- **Structured data processing:** Parse and validate AI output, preserve original lead identifiers and update existing records.
- **Human-in-the-loop outreach:** Send only explicitly approved drafts through a separate Gmail workflow.
- **Conversation tracking:** Associate incoming replies with saved Gmail thread identifiers and lead email addresses.
- **Controlled follow-ups:** Check due dates and existing conversations, prepare follow-up drafts for approval and recheck the thread before sending.
- **Modular orchestration:** Execute discovery, enrichment and analysis sequentially while retaining independent workflow execution for debugging and maintenance.

## System architecture

### 1. Automated lead preparation pipeline

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Campaign Configuration]
    B --> C[Lead Finder V1]
    C --> D[Contact Finder V1]
    D --> E[Project Hunter V1]
    E --> F[Ready for Review]
    C -. Read and write .-> DB[(Google Sheets)]
    D -. Read and update .-> DB
    E -. Read and update .-> DB
    S[Serper Places and Search APIs] -.-> C
    S -.-> D
    G[Google Gemini] -.-> E
```

The Master Workflow invokes the three processing modules in sequence and waits for each to finish. Its Execute Sub-workflow nodes are configured to execute once and provide an empty placeholder when necessary, preventing the demonstrated no-new-lead case from stopping the pipeline prematurely.

### 2. Human-controlled outreach lifecycle

```mermaid
flowchart TD
    A[(Lead Database)] --> B{Human reviews draft}
    B -->|Approved| C[Email Outreach V1]
    C --> D[Gmail: initial message]
    D --> E[Reply Tracking V1]
    E -->|Matching reply| F[Replied]
    A --> G[Follow-up V1]
    G --> H{Due and no incoming reply?}
    H -->|Yes| I[Follow-up Ready]
    I --> J{Human approval}
    J -->|Follow-up Approved| K[Follow-up Sender V1]
    K --> L{Original thread still eligible?}
    L -->|Yes| M[Gmail: threaded follow-up]
    M --> N[Follow-up Sent]
```

This second diagram represents the logical communication lifecycle, not a single connected n8n execution. Sending, reply tracking and follow-ups remain separate from the Master Workflow. A human must review replies and suppression requests before approving messages; V1 does not cover every possible reply or opt-out scenario.

## Workflow modules

The project contains eight importable n8n workflow definitions. Each module has a specific responsibility, allowing it to be tested and maintained independently.

### 01 — Master Workflow V1

[View workflow JSON](workflows/master-workflow-v1.json)

**Purpose:** Central orchestration of lead acquisition and preparation.

- Accepts campaign settings through an Edit Fields node.
- Calls Lead Finder, Contact Finder and Project Hunter in order.
- Waits for child workflow completion before advancing.
- Stops on unhandled workflow errors.
- Keeps outreach outside the automatic acquisition pipeline.

Example campaign configuration:

```json
{
  "industry": "Real Estate",
  "location": "Hyderabad, India",
  "limit": 3
}
```

The limit controls the number of search results retained by Lead Finder. It does not cap all API requests or restrict downstream modules to only newly discovered leads.

### 02 — Lead Finder V1

[View workflow JSON](workflows/lead-finder-v1.json)

**Purpose:** Discover and normalize potential business leads.

The workflow queries the Serper Places API using the configured industry and location. JavaScript transforms the response into a consistent database schema, generates a lead identifier using the available business CID or a fallback, and preserves phone numbers as text.

```mermaid
flowchart TD
    A[Campaign inputs] --> B[Serper Places API]
    B --> C[Normalize and limit results]
    C --> D[Remove duplicates]
    D --> E[Compare against existing database]
    E --> F[Append new lead records]
```

Newly discovered businesses receive the `New` status. Existing lead identifiers are excluded before insertion. This is a basic duplicate-prevention mechanism, not a transactional uniqueness guarantee.

### 03 — Contact Finder V1

[View workflow JSON](workflows/contact-finder-v1.json)

**Purpose:** Enrich incomplete lead records with candidate websites and public email addresses.

```mermaid
flowchart TD
    A[Read leads] --> B[Filter incomplete contacts]
    B --> C{Usable website URL?}
    C -->|Yes| D[Fetch website HTML]
    C -->|No| E[Serper organic search]
    E --> F[Filter website candidates]
    F --> G{Candidate found?}
    G -->|Yes| H[Fetch candidate HTML]
    H -->|Fetch error| R[Retry homepage]
    G -->|No| N[Record unsuccessful lookup]
    D --> I[Extract public emails]
    H -->|Success| I
    R -->|Success| I
    D -->|Fetch error| N
    R -->|Fetch error| N
    I --> J{Email found?}
    J -->|Yes| K[Update contact information]
    J -->|No| N
```

The module uses regular expressions to extract email candidates, removes script and style content, decodes selected HTML entities, filters placeholder addresses and prioritizes addresses matching the website domain. Common directory and social media domains are excluded from candidate website selection.

Website discovery and email extraction are heuristic. A discovered address is not proof of ownership, consent or deliverability. Manual verification is required.

### 04 — Project Hunter V1

[View workflow JSON](workflows/project-hunter-v1.json)

**Purpose:** Transform business records into AI-assisted automation opportunities and outreach drafts.

The module selects `New` leads with syntactically valid email addresses and passes available business metadata to a Gemini-powered Basic LLM Chain.

The prompt instructs the model to:

1. Identify a plausible operational problem relevant to the business.
2. Explain its potential operational impact without claiming it is a verified problem.
3. Propose a realistic automation solution, including trigger, inputs, processing, actions and human involvement.
4. Estimate automation suitability using a defined scoring rubric.
5. Generate a concise subject and a 100–180-word solution-focused outreach email.

JavaScript removes possible Markdown fences, parses JSON, validates required text fields and checks the score range. The original input lead identifier is used for the database update rather than trusting an AI-generated identifier.

Successful records are marked `Ready for Review`. No email is sent by this module.

### 05 — Email Outreach V1

[View workflow JSON](workflows/email-outreach-v1.json)

**Purpose:** Deliver manually approved initial emails.

- Retrieves records with the exact status `Approved`.
- Sends the stored recipient, subject and draft through Gmail.
- Updates the lead status to `Sent` after a successful send response.
- Records Gmail message and thread identifiers in Notes.
- Sets a follow-up date three days later using the configured timezone.

A successful Gmail API response is not proof of inbox delivery. The operator must verify the outcome and avoid blindly retrying a send after a database update failure.

### 06 — Reply Tracking V1

[View workflow JSON](workflows/reply-tracking-v1.json)

**Purpose:** Associate incoming Gmail replies with existing leads.

A Gmail Trigger is configured to poll every minute when enabled. JavaScript compares incoming thread IDs and normalized sender email addresses against `Sent` records, avoiding repeated matches for a lead within the same execution.

Matched leads are marked `Replied`, their pending follow-up date is cleared, and the reply identifier is recorded in Notes.

The current version does not match all later lead statuses, separate-thread replies or distinguish all automated messages from genuine human responses.

### 07 — Follow-up V1

[View workflow JSON](workflows/follow-up-v1.json)

**Purpose:** Prepare a follow-up for a due lead that has not replied in the original thread.

The workflow checks sent leads against their follow-up date, excludes records with recognized suppression markers, retrieves the original Gmail thread and checks for incoming messages. If an incoming reply is detected, it updates the status instead of preparing a new follow-up.

Otherwise, it generates a template-based follow-up draft and marks the record `Follow-up Ready`. The draft is stored for human review and is not sent automatically.

### 08 — Follow-up Sender V1

[View workflow JSON](workflows/follow-up-sender-v1.json)

**Purpose:** Send an approved follow-up within the original Gmail conversation.

Before sending, the module verifies that the lead is `Follow-up Approved`, the original message and thread identifiers match, the original message was sent to the expected recipient, and the conversation contains only that original message. Recognized opt-out or prior-follow-up markers also block the send.

After a successful Gmail Reply operation, it records the follow-up message identifier and changes the status to `Follow-up Sent`.

The locally tested reply operation also copied the sending mailbox. This limitation is documented rather than hidden.

## AI implementation

Kriyavex uses generative AI for interpretation and writing, and conventional code for validation, filtering, identity matching and state changes. The model is not given unrestricted control over Gmail or the database.

### Lead scoring rubric

| Criterion | Maximum points |
|---|---:|
| Industry automation suitability | 30 |
| Potential business value | 30 |
| Implementation feasibility | 25 |
| Available business information | 15 |
| **Total** | **100** |

The model is prompted to follow this rubric; individual component scores are not separately validated. The final score is a preliminary estimate of automation suitability, not a prediction of sales conversion or confirmed purchase intent.

### Structured model output

An illustrative response using fictional business information:

```json
{
  "Lead_ID": "KV-DEMO-001",
  "Business_Problem": "Property inquiries outside office hours may be difficult to manage consistently.",
  "Proposed_Automation": "Capture inquiries, collect buyer requirements, prepare an initial response and route qualified requests to the sales team.",
  "Lead_Score": 85,
  "Email_Subject": "Simplifying your property inquiry process",
  "Email_Draft": "Hi Example Realty team, ..."
}
```

The email prompt emphasizes practical business outcomes, avoids invented achievements and pricing, and instructs the model to distinguish hypotheses from facts. The model receives business metadata rather than independently browsing the company's website; deeper company research remains a human task in V1.

## Technology stack

| Technology | Role in the system |
|---|---|
| [n8n](https://n8n.io/) | Workflow orchestration, triggers, branching and integrations |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Data transformations, email extraction, validation and matching |
| [Serper](https://serper.dev/) | Business discovery and organic website search |
| [Google Gemini](https://ai.google.dev/) | Business analysis, preliminary scoring and outreach generation |
| [Google Sheets](https://workspace.google.com/products/sheets/) | Shared lead database and approval interface |
| [Gmail API](https://developers.google.com/workspace/gmail/api) | Message delivery, thread retrieval and reply tracking |
| OAuth 2.0 | Authorized Google service access |
| [Docker](https://www.docker.com/) | Local self-hosted development environment |
| Git and GitHub | Version control, documentation and portfolio distribution |

## Data model

Google Sheets serves as the central source of lead records. Each workflow reads or updates relevant fields rather than maintaining its own separate database.

| Field group | Columns |
|---|---|
| Identity | `Lead_ID`, `Business_Name`, `Industry` |
| Contact information | `Website`, `Email`, `Phone`, `Location` |
| AI analysis | `Business_Problem`, `Proposed_Automation`, `Lead_Score` |
| Communication | `Email_Subject`, `Email_Draft` |
| Lifecycle | `Status`, `Date_Added`, `Follow_Up_Date` |
| Tracking | `Notes` |

The complete 16-column header template is available in [lead-database-template.csv](docs/lead-database-template.csv).

### Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Review: AI analysis
    state "Ready for Review" as Review
    Review --> Approved: Human approval
    Approved --> Sent: Initial email
    Sent --> Replied: Matching incoming reply
    Sent --> FollowReady: Due and no reply
    state "Follow-up Ready" as FollowReady
    FollowReady --> FollowApproved: Human approval
    state "Follow-up Approved" as FollowApproved
    FollowApproved --> FollowSent: Thread verified and sent
    state "Follow-up Sent" as FollowSent
```

This reflects the implemented V1 status transitions, not every possible production lifecycle. Follow-up preparation replaces the stored subject and draft; the original correspondence remains in Gmail.

## Example use case

Consider an automation agency exploring opportunities in the real estate sector.

A campaign discovers local real estate businesses, identifies candidate public contact channels and generates hypotheses about operational challenges such as repetitive property inquiries. The AI may propose a solution that collects buyer requirements, prepares initial responses and routes relevant inquiries to staff.

A human reviews the company's actual operations and the proposed solution before approving an email. If the recipient responds in the original thread, the reply tracker can update the corresponding lead. If no reply is found and a follow-up is due, the system prepares a draft for a second review.

This example illustrates the intended application. Kriyavex itself is the prospecting and outreach system, not a deployed real estate customer-support assistant.

## Getting started

### Prerequisites

- A compatible n8n installation (local Docker or another supported environment).
- A Serper API key and a Google Gemini API credential.
- Google Sheets and Gmail access with the appropriate APIs and OAuth credentials configured.
- A test mailbox whose owner consents to receiving test messages.

### Installation and configuration

1. Clone or download this repository.

   ```bash
   git clone https://github.com/dinesh-eswar-borra/Kriyavex.git
   cd Kriyavex
   ```

2. Start your n8n instance. The development environment used a local instance at `http://localhost:5678`.
3. Create a Google spreadsheet with a `Leads` tab and import the [database template](docs/lead-database-template.csv). Format lead identifiers and phone numbers as text.
4. Import the seven component workflow JSON files before importing the Master Workflow. Keep the workflows inactive during setup.
5. Create credentials in n8n for Serper Header Auth, Google Gemini, Google Sheets OAuth2 and Gmail OAuth2. Never put API keys in public workflow files.
6. Reconnect each Google Sheets node to your own spreadsheet, select your own Gmail and model credentials, and reselect the three child workflows in the Master Workflow.
7. Confirm the API parameter spelling and other known export issues in [validation.md](docs/validation.md). Select a compatible Gemini model available to your account.
8. Run a small campaign manually and verify the actual database rows. Review and approve only synthetic test records before testing email delivery.

For detailed configuration and testing instructions, see **[Setup Guide](docs/setup.md)**.

## Repository structure

```text
Kriyavex/
├── README.md
├── .gitignore
├── workflows/
│   ├── master-workflow-v1.json
│   ├── lead-finder-v1.json
│   ├── contact-finder-v1.json
│   ├── project-hunter-v1.json
│   ├── email-outreach-v1.json
│   ├── reply-tracking-v1.json
│   ├── follow-up-v1.json
│   └── follow-up-sender-v1.json
└── docs/
    ├── setup.md
    ├── validation.md
    └── lead-database-template.csv
```

## Testing and validation

The original workflows were tested individually in the local n8n environment, and the Master Workflow was tested against the existing database.

| Test scenario | Observed result |
|---|---|
| Business discovery and database insertion | Successful |
| Duplicate lead filtering | Demonstrated in the local pipeline |
| Public email extraction | Successful for selected businesses |
| Gemini analysis and draft generation | Four leads analyzed and saved |
| Initial outreach to test mailbox | Received; one test landed in spam |
| Reply matching | Simulated reply matched and status updated |
| Due follow-up preparation | Draft created and stored |
| Threaded follow-up delivery | Received in original conversation; sender also copied |
| Master orchestration | All three child workflows completed without execution error |
| Fresh-lead end-to-end master run | Not yet demonstrated |
| Sanitized exports | JSON and connection structure checked; not re-executed after sanitization |

### Observed development results

| Metric | Result |
|---|---:|
| Core workflow modules | 8 |
| Businesses in initial discovery dataset | 10 |
| Public email addresses extracted | 4 |
| AI-analyzed leads with outreach drafts | 4 |

These are limited development observations, not production performance benchmarks. No revenue, conversion rate, customer acquisition or measured time savings is claimed.

## Engineering challenges and design decisions

| Challenge | Implemented approach |
|---|---|
| Duplicate businesses | Stable lead identifiers and comparison with existing records |
| Phone numbers interpreted as formulas | Preserve phone values as text |
| Missing or unreliable website links | Organic search, candidate filtering and homepage retry |
| Unstructured AI responses | JSON parsing and required-field validation |
| Repeated analysis of completed leads | Status-based selection of new leads |
| Empty sub-workflow results | Parent workflow placeholder output and sequential execution |
| Connecting replies to leads | Gmail thread identifier and normalized sender matching |
| Premature or unwanted follow-ups | Due-date checks, thread verification and manual approval |
| Sharing an automation project publicly | Sanitized exports, configuration placeholders and private-data exclusions |

These decisions reflect a modular approach to debugging and development: build each capability separately, validate its behavior and then orchestrate the preparation pipeline.

## Security and responsible use

- Credentials, private spreadsheet references, instance identifiers and pinned execution data were removed from the portfolio exports.
- OAuth credentials and API keys must be configured in the user's own n8n environment.
- Initial outreach and follow-up sending require explicit approval statuses.
- Public contact details and AI-generated claims must be manually verified for accuracy, relevance and permitted use.
- Respect opt-outs, applicable privacy and email rules, and provider terms. Do not use this system for unsolicited bulk sending.
- Never publish private lead records, execution payloads or credential backups. The `.gitignore` is a supporting safeguard, not a substitute for reviewing exported files.
- Restrict website fetching to approved public destinations, including redirects, before production deployment.

## Current limitations

V1 deliberately prioritizes a functional, understandable prototype over a fully unattended production system.

- Website matching and email extraction can produce incorrect results; deliverability is not verified.
- Some failed contact lookups may be repeated and create duplicate notes. The website-not-found note and filter are not fully aligned.
- The exported Serper HTTP nodes contain `g1` and `h1` parameter spellings; review these against the API's `gl` and `hl` parameters before deployment.
- Downstream modules process eligible records across the shared database, not strictly the current campaign.
- Same-thread reply matching currently covers `Sent` leads, not every later status or separate conversation.
- Gmail threaded follow-ups may include an unnecessary self-copy.
- Concurrent executions, send/update failures and reply/send races require stronger idempotency and suppression controls.
- AI-generated analysis is a hypothesis and must be checked by a human.

See the complete [Validation and Known Limitations](docs/validation.md) document for details.

## Future roadmap

The following items are planned improvements, not implemented features of the current version:

- [ ] Fresh-lead integration tests and automated regression testing.
- [ ] Improved website discovery, bounded retries and email verification.
- [ ] More complete reply tracking and reliable opt-out suppression.
- [ ] Idempotent sending, concurrency controls and safer error recovery.
- [ ] Campaign-specific processing and more detailed monitoring.
- [ ] Secure deployment configuration and operational audit logs.
- [ ] CRM integrations and a dedicated lead-management dashboard.
- [ ] Business-specific conversational AI demonstrations and client-facing automation solutions.

## Skills demonstrated

Workflow automation · API integration · JavaScript data processing · Prompt engineering · Structured LLM output validation · OAuth authentication · Data modeling · Conditional branching · Error handling · Modular system design · Docker-based development · GitHub documentation · Human-in-the-loop automation

---

<div align="center">

**Kriyavex — turning repetitive business development tasks into structured, AI-assisted workflows.**

Developed by Dinesh Eswar Borra · [GitHub Profile](https://github.com/dinesh-eswar-borra)

</div>
