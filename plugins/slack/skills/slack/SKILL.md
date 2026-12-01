---
name: slack
description: Read and act in the user's Slack workspace with curl commands through the Slack Web API, using the Superconductor Slack app's bot token. Use this skill to find channels, read messages and threads, look up users, download shared files, and post or react when the user asks.
---

# Slack: Read and act in Slack via the Slack Web API

Call the Slack Web API (https://docs.slack.dev/reference/methods) with curl and `Authorization: Bearer $SLACK_BOT_TOKEN`. The token is the Superconductor Slack app's bot token, so anything it posts or changes appears as coming from the app, not the user.

**Only make changes in Slack, like posting a message, joining a channel, or adding a reaction, when the user asks.**
