# AI-Powered Recruiter Outreach Automation

An AI-assisted job application outreach workflow built with **n8n, Ollama, Python and Gmail**.

The system reads job descriptions, extracts structured information using a locally hosted LLM, matches opportunities against a candidate profile, generates personalized application emails, validates recipients, and prepares emails with a PDF resume attachment.

## Workflow Demo

![Recruiter Outreach Automation Workflow](assets/workflow-demo.gif)


The workflow is designed to prioritize privacy, accuracy, human approval and duplicate prevention.

> **Important:** This project is intended for relevant, individualized job applications—not unsolicited mass mailing. Review and approve every application before sending.

---

## Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [Prerequisites](#prerequisites)
5. [Project Structure](#project-structure)
6. [Installation](#installation)
7. [Ollama Configuration](#ollama-configuration)
8. [n8n Configuration](#n8n-configuration)
9. [Prepare Input Files](#prepare-input-files)
10. [Build the n8n Workflow](#build-the-n8n-workflow)
11. [Configure Gmail OAuth](#configure-gmail-oauth)
12. [Attach Your Resume](#attach-your-resume)
13. [Email Validation and Duplicate Protection](#email-validation-and-duplicate-protection)
14. [Human Approval and Sending](#human-approval-and-sending)
15. [Error Handling and Retries](#error-handling-and-retries)
16. [Security Recommendations](#security-recommendations)
17. [Testing](#testing)
18. [Troubleshooting](#troubleshooting)
19. [Future Improvements](#future-improvements)

---

## Features

- Extract multiple job opportunities from text files.
- Use a locally hosted LLM to structure job descriptions.
- Generate personalized application emails for each opportunity.
- Tailor emails using a professional profile and work experience.
- Validate recruiter email addresses.
- Prevent duplicate applications.
- Attach a PDF resume automatically.
- Integrate with Gmail using OAuth 2.0.
- Review generated applications before sending.
- Process applications individually.
- Maintain a record of sent, failed and skipped applications.
- Keep LLM inference local using Ollama.

## Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Read Jobs File]
    B --> C[Extract Text]
    C --> D[Ollama: Extract Job Details]
    D --> E[Python: Parse and Validate Jobs]
    E --> F[Attach Candidate Profile]
    F --> G[Ollama: Generate Emails]
    G --> H[Merge Original Job Data]
    H --> I[Python: Parse Generated Emails]
    I --> J[Python: Validate Recipients]
    J --> K[Read Resume PDF]
    K --> L[Merge Job Data and PDF]
    L --> M[Create Gmail Drafts]
    M --> N[Human Review in Gmail]
    N --> O[Manual Send]
    O --> P[Log Application Status]
```

The diagram represents the recommended approval-first design. If you later enable automatic sending, place the approval gate before the sending branch.

## Technology Stack

| Component | Technology |
|---|---|
| Workflow automation | n8n |
| Local LLM runtime | Ollama |
| Language model | Qwen 2.5 3B |
| Programming | Python |
| Email provider | Gmail |
| Authentication | Google OAuth 2.0 |
| Containerization | Docker Compose |
| Input format | Text files |
| Resume format | PDF |

## Prerequisites

This setup was developed for:

- Ubuntu 26.04.1 LTS
- 16 GB RAM
- Intel integrated graphics
- Docker and Docker Compose
- Native Ollama installation
- Gmail account

The model used is `qwen2.5:3b`.

## Project Structure

Create the project directory:

```bash
mkdir -p ~/Desktop/recruiter-outreach/data
cd ~/Desktop/recruiter-outreach
```

Recommended structure:

```text
recruiter-outreach/
│
├── docker-compose.yml
├── .env
├── .gitignore
├── n8n-task-runners.json
│
├── data/
│   ├── jobs.txt
│   └── resume.pdf
│
├── logs/
│
└── README.md
```

Do not commit `.env`, personal job data, recruiter contact lists, your resume or generated emails to GitHub.

## Installation

### 1. Install Docker

Install Docker Engine and the Docker Compose plugin using the official Ubuntu instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify:

```bash
docker --version
docker compose version
```

### 2. Create environment variables

Generate a strong encryption key:

```bash
openssl rand -hex 32
```

Create `.env`:

```bash
nano .env
```

Example:

```env
N8N_ENCRYPTION_KEY=REPLACE_WITH_GENERATED_SECRET
N8N_RUNNERS_AUTH_TOKEN=REPLACE_WITH_ANOTHER_SECRET
TZ=Asia/Kolkata
GENERIC_TIMEZONE=Asia/Kolkata
```

Generate a separate random secret for the runner token.

Never publish these values.

### 3. Configure Docker Compose

The working setup uses the following pinned image versions:

```yaml
n8nio/n8n:3.4.4-a527b5e
n8nio/runners:3.4.4-a527b5e
```

The n8n service uses:

- Container name: `recruiter-n8n`
- Host binding: `127.0.0.1:5678`
- Persistent volume: `n8n_data`
- Data directory: `/files/recruiters`
- Host-to-container Ollama access through `host.docker.internal`
- External task runners for Python execution

The runner service uses:

- Container name: `recruiter-task-runners`
- Matching n8n runner image version
- Task broker URI: `http://n8n:5679`
- Shared runner authentication token

**Important:** Keep the task runner service and its `n8n-task-runners.json` configuration synchronized with the same n8n image version. Use the configuration from your working installation when reproducing this setup; do not expose runner tokens or encryption keys.

The n8n service should include:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"

volumes:
  - n8n_data:/home/node/.n8n
  - ./data:/files/recruiters:ro

ports:
  - "127.0.0.1:5678:5678"
```

Also configure:

```yaml
environment:
  - TZ=Asia/Kolkata
  - GENERIC_TIMEZONE=Asia/Kolkata
  - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
  - N8N_RUNNERS_ENABLED=true
  - N8N_RUNNERS_MODE=external
  - N8N_RUNNERS_AUTH_TOKEN=${N8N_RUNNERS_AUTH_TOKEN}
  - N8N_RESTRICT_FILE_ACCESS_TO=/files/recruiters
```

The main service and runner service must also have the matching task broker and Python runner settings.

Start the containers:

```bash
sudo docker compose up -d
```

Check:

```bash
sudo docker compose ps
```

Open:

http://localhost:5678

Create your n8n owner account.

### 4. Configure Python task runners

The workflow uses Python Code nodes.

The Python runner must permit the standard-library modules used in the workflow, including:

- `json`
- `re`

In the runner configuration, allow these imports using the runner's standard-library allowlist.

The working Python runner configuration uses:

```json
{
  "env-overrides": {
    "N8N_RUNNERS_STDLIB_ALLOW": "re,json"
  }
}
```

Keep the broker URI in the task-runner service environment, not inside `env-overrides`.

Restart the runner after changing its configuration:

```bash
sudo docker compose restart recruiter-task-runners
```

Test Python execution inside n8n:

```python
import json
import re

return [{
    "json": {
        "python": "working",
        "json": json.dumps({"status": "ok"}),
        "regex": bool(re.fullmatch(r"\d+", "123"))
    }
}]
```

Use **Run Once for All Items**.

## Ollama Configuration

### 1. Install Ollama

Official installation instructions:

https://ollama.com/download

Verify:

```bash
ollama --version
```

### 2. Download the model

```bash
ollama pull qwen2.5:3b
```

Verify:

```bash
ollama list
```

### 3. Start Ollama

```bash
ollama serve
```

If Ollama is already running as a systemd service, use:

```bash
sudo systemctl status ollama
```

### 4. Allow Docker to access Ollama

Ollama must listen on an address reachable from the Docker network.

The working configuration uses:

```text
OLLAMA_HOST=172.17.0.1:11434
```

Configure the systemd service override:

```bash
sudo systemctl edit ollama
```

Add the appropriate environment override:

```ini
[Service]
Environment="OLLAMA_HOST=172.17.0.1:11434"
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verify the API from the n8n container:

```bash
sudo docker exec recruiter-n8n \
  sh -c 'wget -qO- http://host.docker.internal:11434/api/tags'
```

The expected output includes the installed model.

**Security:** Do not expose Ollama's API publicly. Restrict access to the local machine and trusted Docker network.

---

## Prepare Input Files

### 1. Job descriptions

Create:

```text
data/jobs.txt
```

Example:

```text
Company: Google
Job Title: Machine Learning Engineer
Location: Bangalore
Recruiter Email: recruiter@example.com

Job Description:
Looking for a Machine Learning Engineer
with experience in Python, NLP, ML pipelines
and production AI systems.

========================================

Company: Microsoft
Job Title: Applied AI Engineer
Location: Hyderabad
Recruiter Email: recruiter@example.com

Job Description:
Looking for an Applied AI Engineer with
experience in LLMs, RAG, cloud platforms
and enterprise AI applications.
```

Each opportunity must be separated by:

```text
========================================
```

Use actual recruiter addresses before sending. The example addresses above are placeholders.

### 2. Resume

Place your PDF here:

```text
data/resume.pdf
```

The filename can be changed, provided the n8n file-reading node uses the matching path.

Inside n8n, the mounted path is:

```text
/files/recruiters/resume.pdf
```

---

## Build the n8n Workflow

Create a new workflow called:

**AI Recruiter Outreach Automation**

### Node 1: Manual Trigger

Add:

```text
Manual Trigger
```

This allows you to start a run deliberately.

### Node 2: Read Jobs File

Add:

```text
Read/Write Files from Disk
```

Configuration:

| Setting | Value |
|---|---|
| Operation | Read File(s) From Disk |
| File Path | `/files/recruiters/jobs.txt` |

### Node 3: Extract From File

Add:

```text
Extract From File
```

Select the operation for extracting text from the input file.

Set the output field name to:

```text
resume
```

This field contains the text extracted from `jobs.txt`. The name is simply a field name; it does not mean the content is a resume.

### Node 4: Attach Candidate Profile

Add an Edit Fields node, named:

```text
Resume
```

Add a field:

```text
professional_profile
```

Use a static string containing your accurate professional details.

Suggested structure:

```text
Name: John Doe

Current Role: MTS-3 AI Engineer
Current Organization: InfoCompanyABC
Experience: Approximately 3 years

Professional Summary:
AI/ML Engineer experienced in building
production AI applications, LLM-powered
systems, document intelligence and RAG.

Technical Skills:
Python, C++, NLP, OCR, Document Intelligence,
LLMs, RAG, Agentic AI, LangChain, Milvus,
MongoDB Atlas Vector Search, AWS, FastAPI,
Docker, Linux and Git.

Current Experience:
InfoCompanyABC - MTS-3 AI Engineer
June 2026 - Present

Previous Experience:
InfoCompanyABC2 - Machine Learning Engineer
August 2023 - May 2026

Target Roles:
AI Engineer, ML Engineer, Applied AI Engineer,
GenAI Engineer.
```

Keep the profile factual. Update it whenever your employment details or skills change.

Ensure the node retains incoming fields.

### Node 5: Ollama - Extract Job Details

Add:

```text
HTTP Request
```

Configuration:

| Setting | Value |
|---|---|
| Method | POST |
| URL | `http://host.docker.internal:11434/api/chat` |
| Send Body | Enabled |
| Body Content Type | JSON |
| Specify Body | Expression |

Use:

```javascript
{{ JSON.stringify({
  model: "qwen2.5:3b",
  stream: false,
  format: "json",
  messages: [
    {
      role: "system",
      content: "Extract all distinct job opportunities. Return valid JSON with a jobs array. Each job must contain company, job_title, recruiter_email, location, requirements, responsibilities, experience_required and key_skills. Never invent missing details. Use empty strings for unavailable fields."
    },
    {
      role: "user",
      content: "Extract all job opportunities from this text:\n\n" + $json.resume
    }
  ]
}) }}
```

### Node 6: Parse and Validate Jobs

Add a Python Code node.

Mode:

```text
Run Once for All Items
```

Code:

```python
import json

response = _items[0]["json"]["message"]["content"]
parsed = json.loads(response)

jobs = parsed.get("jobs", [])

results = []
seen = set()

for job in jobs:
    email = str(job.get("recruiter_email", "")).strip().lower()
    company = str(job.get("company", "")).strip()
    title = str(job.get("job_title", "")).strip()

    if not email or not company or not title:
        continue

    unique_key = (
        email,
        company.lower(),
        title.lower()
    )

    if unique_key in seen:
        continue

    seen.add(unique_key)

    results.append({
        "json": {
            **job,
            "recruiter_email": email
        }
    })

return results
```

This separates the jobs into individual n8n items.

Different companies and job titles can use the same test email address without one being discarded.

### Node 7: Attach Candidate Profile to Each Job

Connect the validated jobs to the `Resume` Edit Fields node.

Ensure that each output item contains:

- Job information
- Recruiter email
- Professional profile

### Node 8: Ollama - Generate Application Email

Add another HTTP Request node.

Configuration:

| Setting | Value |
|---|---|
| Method | POST |
| URL | `http://host.docker.internal:11434/api/chat` |
| Body Content Type | JSON |
| Specify Body | Expression |

Body:

```javascript
{{ JSON.stringify({
  model: "qwen2.5:3b",
  stream: false,
  format: "json",
  messages: [
    {
      role: "system",
      content: `You are an expert professional job application email writer.

Generate concise, natural and personalized application emails.

STRICT RULES:
1. The candidate is currently employed at InfoCompanyABC as an MTS-3 AI Engineer.
2. Never imply that the candidate has left their current employer.
3. Use only facts explicitly present in the candidate profile.
4. Never invent achievements, responsibilities or qualifications.
5. Connect actual experience to job requirements.
6. Do not assume the recruiter's name from their email address.
7. Use Dear Hiring Team unless a name is explicitly supplied.
8. Subject must appear only in the subject field.
9. Do not claim a resume is attached unless the workflow will attach it.
10. Keep the email concise and professional.
11. Avoid exaggerated claims and generic filler.

Return valid JSON in this exact format:
{"subject":"","body":""}`
    },
    {
      role: "user",
      content:
        "Candidate profile:\n" +
        $json.professional_profile +
        "\n\nJob details:\n" +
        JSON.stringify($json, null, 2) +
        "\n\nGenerate the application email."
    }
  ]
}) }}
```

### Node 9: Merge Original Job Data

Add:

```text
Merge
```

Configuration:

| Setting | Value |
|---|---|
| Mode | Combine |
| Combine By | Position |

Connect:

- Input 1: Original job data from `Resume`
- Input 2: Ollama email-generation response

This preserves job fields while adding the LLM response.

### Node 10: Parse Generated Emails

Add a Python Code node.

Mode:

```text
Run Once for All Items
```

Code:

```python
import json

results = []

for item in _items:
    data = item["json"]

    response = data["message"]["content"]
    email_data = json.loads(response)

    subject = str(email_data.get("subject", "")).strip()
    body = str(email_data.get("body", "")).strip()
    recipient = str(data.get("recruiter_email", "")).strip().lower()

    # Remove an accidental resume-attachment claim.
    body = "\n".join(
        line for line in body.splitlines()
        if not (
            "resume" in line.lower()
            and (
                "attach" in line.lower()
                or "attached" in line.lower()
            )
        )
    ).strip()

    if not subject or not body or not recipient:
        continue

    results.append({
        "json": {
            "company": data.get("company", ""),
            "job_title": data.get("job_title", ""),
            "location": data.get("location", ""),
            "recruiter_email": recipient,
            "subject": subject,
            "body": body
        }
    })

return results
```

### Node 11: Validate Recipients

Add another Python Code node.

Mode:

```text
Run Once for All Items
```

Code:

```python
import re

results = []
seen_applications = set()

blocked_domains = {
    "example.com",
    "example.org",
    "example.net",
    "example.invalid",
    "localhost",
    "test.com"
}

for item in _items:
    data = item["json"]

    recipient = str(data.get("recruiter_email", "")).strip().lower()
    subject = str(data.get("subject", "")).strip()
    body = str(data.get("body", "")).strip()
    company = str(data.get("company", "")).strip().lower()
    title = str(data.get("job_title", "")).strip().lower()

    if not all([recipient, subject, body, company, title]):
        continue

    if not re.fullmatch(
        r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}",
        recipient
    ):
        continue

    domain = recipient.rsplit("@", 1)[1]

    if domain in blocked_domains:
        continue

    application_key = (recipient, company, title)

    if application_key in seen_applications:
        continue

    seen_applications.add(application_key)

    data["recruiter_email"] = recipient
    results.append(item)

return results
```

This prevents duplicates within the current execution.

**Important:** This in-memory check does not prevent duplicates across separate workflow executions. For production use, add persistent send history as described below.

---

## Configure Gmail OAuth

### 1. Create a Google Cloud project

Open:

https://console.cloud.google.com/

Create a project called:

```text
Recruiter Outreach Automation
```

### 2. Enable Gmail API

Navigate to:

```text
APIs & Services → Library
```

Search for:

```text
Gmail API
```

Enable it.

### 3. Configure OAuth consent screen

Navigate to:

```text
Google Auth Platform → Branding
```

Set the application name:

```text
Recruiter Outreach Automation
```

Configure:

- Audience: External, if applicable
- Add your Gmail account as a test user when the app is in Testing mode.

### 4. Create OAuth credentials

Navigate to:

```text
Google Auth Platform → Clients
```

Create an OAuth client:

```text
Application Type: Web application
```

Add the redirect URI displayed by your n8n Gmail credential.

For the local installation, the URI is:

```text
http://localhost:5678/rest/oauth2-credential/callback
```

Copy the Client ID and Client Secret into the n8n Gmail OAuth credential.

Never publish the Client Secret.

### 5. Connect Gmail in n8n

Create a Gmail credential and authorize your account.

Use the Gmail node to create drafts or send messages.

The connected OAuth account determines the sender address.

---

## Attach Your Resume

### Node 12: Read Resume PDF

Add:

```text
Read/Write Files from Disk
```

Configuration:

| Setting | Value |
|---|---|
| Operation | Read File(s) From Disk |
| File Path | `/files/recruiters/resume.pdf` |

The binary property is:

```text
data
```

The file metadata should show:

```text
fileName: resume.pdf
mimeType: application/pdf
```

### Node 13: Merge Resume with Application Data

The file-reading node may output binary data without retaining the original JSON fields.

Add a Merge node:

| Setting | Value |
|---|---|
| Mode | Combine |
| Combine By | Position |

Connections:

- Input 1: Validated application data
- Input 2: Resume file-reading output

The result must contain both:

```text
JSON:
  recruiter_email
  company
  job_title
  subject
  body

Binary:
  data
    resume.pdf
```

Verify that the Merge node produces the expected number of application items.

For two applications, it must produce two items. If the file node produces only one item, do not assume Position matching will replicate it; adjust the file-processing branch so that there is one binary attachment per application.

---

## Human Approval and Sending

### Recommended: Create Gmail Drafts First

Use the Gmail node:

```text
Resource: Draft
Operation: Create
```

Configure:

| Field | Expression |
|---|---|
| To | `{{ $json.recruiter_email }}` |
| Subject | `{{ $json.subject }}` |
| Message | `{{ $json.body }}` |
| Email Type | Text |

Under Options, configure Attachments:

```text
Input Data Field Name: data
```

This tells Gmail to attach the binary content stored under the `data` property.

Review each draft in Gmail:

- Confirm recipient.
- Confirm company and job title.
- Check subject and email body.
- Verify the resume attachment.
- Send only after approval.

This provides a genuine human approval step. A draft being created is not the same as an email being sent.

### If enabling automatic sending later

Only send approved applications.

Use:

```text
Loop Over Items
```

Batch Size:

```text
1
```

Then add a Wait node between individual sends.

Start with a conservative delay of 2–5 minutes. This is an operational precaution, not a guarantee against Gmail restrictions.

---

## Email Validation and Duplicate Protection

The current Python validation protects against:

- Empty recipients.
- Invalid email syntax.
- Placeholder email domains.
- Missing subject or body.
- Duplicate company/role applications within a run.

For reliable operation across multiple executions, introduce a persistent application log.

Suggested fields:

| Field | Description |
|---|---|
| application_key | Unique application identifier |
| company | Employer |
| job_title | Position |
| recruiter_email | Recipient |
| subject | Email subject |
| status | Draft, approved, sent, failed, skipped |
| gmail_message_id | Gmail message ID |
| created_at | Creation timestamp |
| sent_at | Send timestamp |
| error | Failure details |

Use a persistent database or another durable store. Before creating or sending an application, check whether its application key already exists.

Do not mark an application as sent before Gmail confirms acceptance.

---

## Error Handling and Retries

Network and DNS errors can be temporary.

However, a timeout does not always mean Gmail rejected the message.

A safe policy is:

1. Record the error and the application key.
2. Check whether Gmail accepted the message, where possible.
3. Retry only when the failure is known to be transient and the original send is known not to have succeeded.
4. Avoid blindly retrying ambiguous send failures.
5. Never retry invalid-recipient or authentication failures without fixing the underlying problem.

Use n8n Error Workflows or an error-handling branch to log failures.

Do not treat a failed HTTP response as proof that no email was sent.

---

## Security Recommendations

- Keep n8n bound to `127.0.0.1:5678`.
- Protect the n8n owner account.
- Use a strong encryption key.
- Never commit `.env` or OAuth credentials.
- Keep the resume and recruiter lists out of public repositories.
- Restrict access to Ollama.
- Use legitimate, individually relevant recruiter contacts.
- Validate addresses before sending.
- Avoid sending multiple applications to the same recipient accidentally.
- Require approval before sending.
- Keep a persistent application log.
- Stop sending if Gmail returns quota or abuse-related errors.
- Do not automate unsolicited follow-ups.
- Do not use retries to bypass Gmail rate limits.

Gmail's published sending limits are ceilings, not safe daily targets. Sending below a quota does not guarantee inbox placement or prevent restrictions.

---

## Testing

Before real use, test the following:

| Test | Expected result |
|---|---|
| One job description | One application item |
| Two job descriptions | Two application items |
| Same test recipient, different jobs | Both retained |
| Duplicate same company and role | Duplicate rejected |
| Invalid email | Rejected |
| Placeholder email | Rejected |
| Missing subject | Rejected |
| Missing body | Rejected |
| Missing resume PDF | Workflow stops before sending |
| Resume attachment | Correct PDF attached |
| Gmail OAuth failure | Error logged |
| Gmail send success | Message ID recorded |
| Workflow run repeated | Previously sent application not resent |

Always test using your own address before using real recruiter contacts.

---

## Troubleshooting

### Ollama connection refused

Check:

```bash
sudo systemctl status ollama
```

Check Docker connectivity:

```bash
sudo docker exec recruiter-n8n \
  sh -c 'wget -qO- http://host.docker.internal:11434/api/tags'
```

### Python Code node cannot import modules

Check the external task runner configuration and standard-library allowlist.

Restart the runner after configuration changes.

### Gmail says the recipient is empty

Check the output of the node immediately before Gmail.

Verify:

```text
recruiter_email
subject
body
```

If a file-reading node replaced the JSON output, merge the original job data with the binary attachment before Gmail.

### PDF is not attached

Check:

```text
Binary → data
```

The binary property name must match Gmail's attachment field:

```text
data
```

### Only one application is generated

Inspect the first Python parsing node and the recipient validation node.

Do not deduplicate solely by email address. Different jobs can legitimately share a test recipient.

### Gmail sends duplicate emails

Check whether retry settings caused an ambiguous send to be repeated.

Also check the persistent application log before resending.

### n8n attribution footer appears

In the Gmail node, inspect Options and disable the n8n attribution option if available in your node version.

---

## Future Improvements

- CSV/XLSX recruiter input.
- Persistent SQLite or PostgreSQL application history.
- Application status dashboard.
- Human approval interface inside n8n.
- Better job-to-profile relevance scoring.
- Email quality evaluation.
- Structured logging.
- Error notification workflow.
- Resume version management.
- Exportable application reports.

---

## Disclaimer

This is a personal job-application automation project.

It does not guarantee that emails will reach inboxes, that recruiters will respond, or that Gmail will never impose account restrictions.

Use it responsibly and follow Google's applicable Gmail policies.

**Built with n8n + Ollama + Python + Gmail.**
