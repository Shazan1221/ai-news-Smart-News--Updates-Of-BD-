## What it does
- Fetches top 5 tech headlines daily via NewsData.io
- Summarizes them using Claude AI (Anthropic)
- Delivers a clean digest to Telegram every morning automatically

## Tools Used
- n8n (workflow automation)
- Claude Haiku API (AI summarization)
- NewsData.io (news source)
- Telegram Bot API (delivery)

## Architecture
Schedule Trigger → Fetch News → Extract Headlines → Build Prompt → Claude AI → Send to Telegram
