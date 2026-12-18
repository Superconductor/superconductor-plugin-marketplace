---
name: slack
description: Read and act in the user's Slack workspace through Superconductor's Slack API proxy. Use this skill to read messages and threads, find channels and users, download or upload files, and make changes in Slack that the user asks for.
---

# Slack: Read and act in Slack through Superconductor

Call [Slack Web API methods](https://docs.slack.dev/reference/methods) at `$SC_APP_URL/api/slack/<method>`. Send no authentication token. Requests use the Superconductor Slack app's identity, not the user's.

```bash
curl -sS -X POST "${SC_APP_URL%/}/api/slack/conversations.history" \
  -H 'Content-Type: application/json' \
  -d '{"channel": "C0123456789", "limit": 50}'
```

Send params as a JSON body or as a form. Responses are Slack's, except where Superconductor filters them or returns its own errors, so always check `ok` and `error`.

Pass conversation, user and file IDs, not channel names. To find a channel's ID from its name, call `users.conversations` first: Superconductor answers it from its own copy of the channels its Slack app is in, without calling Slack. Call `conversations.list` only when the channel isn't there.

**Only make changes in Slack, like posting a message, joining a channel, or adding a reaction, when the user asks.**

## What Superconductor allows

Access checks cover your owner if you're a personal assistant, or every member of your Superconductor workspace otherwise.

- Public channels: allowed, unless one of those users is a Slack guest who isn't in the channel.
- Private channels and group DMs: allowed only if all of those users are in the conversation.
- DMs: sending is allowed. Reading is allowed only if all of those users are in the DM.
- Files, canvases and lists: allowed if a conversation they're shared in is. New ones must be shared in a channel.
- Creating channels: private channels and group DMs can be created only when the access checks cover a single user, as for a personal assistant or any agent in a one-member workspace. Superconductor adds that user to every channel and group DM you create. Otherwise, use `conversations.invite` to add members to new public channels.

A refused call returns `"ok": false` with `"error": "superconductor_access_denied"` and a `detail`. Don't retry it another way; tell the user what you couldn't access. If you aren't a personal assistant, suggest trying a personal assistant, whose access checks cover only its owner. Methods Superconductor doesn't proxy return `"error": "unknown_method"`.

## Downloading files

Download files through Superconductor by file ID, since Slack's file URLs need the app's token:

```bash
curl -sS -o screenshot.png "${SC_APP_URL%/}/api/slack/file_downloads/F0123456789"
```

## Uploading files

For file uploads, call `files.getUploadURLExternal` and `files.completeUploadExternal` through Superconductor, but POST file contents directly to the returned `upload_url`. Superconductor requires `channel_id` when completing the upload, so choose the destination channel first.
