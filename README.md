# Autonomous Dark-Pattern Negotiator (n8n Agent)

[![Live Savings Dashboard](https://img.shields.io/badge/Live_Demo-Savings_Dashboard-10b981?style=for-the-badge)](https://tanishka08446.github.io/dark-pattern-negotiator/dashboard/)

An autonomous AI consumer-advocacy workflow built on **n8n** and **Groq (`llama-3.3-70b-versatile`)** that detects digital dark patterns—such as silent free-trial auto-renewals, hidden cancellation barriers, and SLA delivery/outage failures—and conducts multi-turn email negotiations until a refund or cancellation is confirmed.

## Architecture

1. **Trap Ingestion & Forensic Classification:** Monitors incoming emails for renewal traps, price hikes, and service delays, extracting vendor contact details, reference IDs, and financial exposure into structured JSON.
2. **Policy-Grounded Claim Drafting:** Generates concise, formal cancellation or SLA compensation notices (defaulting to safe Gmail Draft mode via `auto_send_enabled = false` until toggled).
3. **Obstruction & Deflection State Machine:** Tracks vendor replies in `consumer_trap_log`. If a vendor stalls or enforces phone-call gatekeeping, the agent automatically counters with a Tier-2 escalation.
4. **Live Savings Telemetry (`/savings-stats`):** Exposes a CORS-enabled JSON endpoint consumed by the included `dashboard/index.html` frontend.

## Quick Self-Hosted Setup (Zero-Cost Stack)

1. **Start n8n via Docker:**
   ```bash
   cp .env.example .env
   docker compose up -d
