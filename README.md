Recruiter Outreach & Auto-Reply Pipeline (n8n)
An end-to-end agentic recruitment outreach system built with n8n, LLM inference, PostgreSQL, and Gmail API.
Pipeline Overview
Pipeline 1 — Outbound Outreach (runs daily at 9AM)
PostgreSQL (fetch 10 pending leads)
    → Claude LLM (generate personalized email per recruiter)
    → Gmail API (send email)
    → PostgreSQL (mark as sent)
Pipeline 2 — Inbound Reply Handler (webhook-triggered)
Microsoft Graph API / Gmail Webhook (inbound reply)
    → Parse email body
    → Claude LLM (classify intent)
    → Route: INTERESTED / FOLLOW_UP_NEEDED / NOT_INTERESTED / UNSUBSCRIBE
    → PostgreSQL (update lead status)
Features

Rate-limited outreach — max 10 emails/day to avoid bot detection
LLM-personalized emails — Claude generates a unique email per recruiter/company
Intent classification — LLM classifies replies into 5 categories automatically
DAG-based workflow — n8n orchestrates the full pipeline as a directed acyclic graph
Zero manual intervention — from scraping to reply handling, fully automated
PostgreSQL tracking — all lead metadata, outreach status, reply intent stored persistently

PostgreSQL Schema
sqlCREATE TABLE leads (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255) UNIQUE,
    company VARCHAR(255),
    linkedin_url TEXT,
    outreach_status VARCHAR(50) DEFAULT 'pending',
    outreach_count INTEGER DEFAULT 0,
    reply_intent VARCHAR(50),
    last_outreach_at TIMESTAMP,
    replied_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE follow_ups (
    id SERIAL PRIMARY KEY,
    lead_email VARCHAR(255),
    action VARCHAR(100),
    scheduled_at TIMESTAMP,
    completed BOOLEAN DEFAULT FALSE
);
Setup
1. Import the workflow

Open n8n → Workflows → Import from File
Select recruiter_outreach_pipeline.json

2. Configure credentials in n8n
CredentialTypeUsed ForPostgreSQLPostgresLead trackingGmail OAuth2OAuth2Sending emailsANTHROPIC_API_KEYEnvironment variableLLM inference
3. Set environment variable
ANTHROPIC_API_KEY=your_key_here
4. Set up the webhook

Activate the workflow
Copy the webhook URL from the "Webhook — Inbound Reply Trigger" node
Register it with Microsoft Graph API or Gmail push notifications

5. Seed leads into PostgreSQL
You can use PhantomBuster's LinkedIn Recruiter Scraper to export recruiter data as CSV, then import into the leads table.
Tech Stack

n8n — workflow orchestration (DAG-based)
Claude (Anthropic) — LLM for email generation + intent classification
Gmail API — outbound email delivery
Microsoft Graph API — inbound reply webhook
PostgreSQL — metadata store and status tracking
PhantomBuster — LinkedIn profile scraping

Workflow Diagram
[Cron: 9AM] ──► [Fetch 10 leads from PG] ──► [LLM: Generate Email] ──► [Gmail: Send] ──► [PG: Mark Sent]

[Webhook] ──► [Parse Reply] ──► [LLM: Classify Intent] ──► [Switch]
                                                                  ├── INTERESTED      ──► [PG + Queue Follow-up]
                                                                  ├── FOLLOW_UP       ──► [PG Update]
                                                                  ├── NOT_INTERESTED  ──► [PG Update]
                                                                  └── UNSUBSCRIBE     ──► [PG Update]
Resume Reference

"Architected an end-to-end agentic outreach pipeline: PhantomBuster scrapes LinkedIn recruiter profiles → n8n DAG-based workflow orchestrates rate-limited outreach (10/day) → Gmail API delivers personalized emails automatically; all lead metadata, outreach status, and response classifications persisted in PostgreSQL for structured tracking."
