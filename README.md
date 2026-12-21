# Multi-Agent Research Assistant (n8n)

A portfolio-ready n8n workflow that coordinates research, fetches recent OpenAlex works, extracts paper metadata and abstracts, runs analysis and fact-checking, drafts a report, then writes and exports a Google Docs/Drive report.

## Project contents

- `workflows/main_agent.json` is the actual workflow you uploaded. Private credential identifiers and Google document/file/folder IDs have been replaced with setup placeholders.
- `workflows/research_coordinator_agent.json`, `analysis_agent.json`, `fact_checking_agent.json`, and `report_agent.json` are standalone starter templates named after the actual agent nodes in the uploaded workflow. They are not separately exported from your original workflow; configure credentials and adapt them before connecting as sub-workflows.
- `screenshots/workflow.png` is a high-resolution diagram reconstructed from the uploaded workflow's nodes and connections. `sample_output.png` is an illustrative report layout, not a run result.
- `examples/input.json` reflects the topic and settings in the original workflow. `output.json` is explicitly illustrative.

## Run locally with Docker

1. Install Docker Desktop and start it.
2. Copy `.env.example` to `.env`; set a unique `N8N_ENCRYPTION_KEY`. Keep `.env` private.
3. Start n8n: `docker compose up -d`
4. Open `http://localhost:5678`, create the local owner account, then import `workflows/main_agent.json`.
5. Create or select your OpenRouter credential in n8n and reconnect Google Docs and Google Drive credentials. Replace the document/file/folder placeholders with your own Google resources.
6. Review node settings and run a test execution.

## GitHub

Create a GitHub repository, then run from this directory:

```bash
git init
git add .
git commit -m "Add n8n multi-agent research assistant"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/Multi-Agent-AI-System.git
git push -u origin main
```

Never commit `.env`, API keys, OAuth tokens, or private workflow data. Check workflow JSON before making the repository public.

## Architecture

Manual trigger → introductory OpenRouter request → Research Input → Research Coordinator Agent → OpenAlex search → Python abstract reconstruction → Analysis Agent → Fact-Checking Agent → Report Agent → final report → Google Docs creation/update → Google Drive download/upload.

The original uses configured credentials in n8n and references Google resources. Importing JSON does not carry those secret values or grant access to those accounts.
