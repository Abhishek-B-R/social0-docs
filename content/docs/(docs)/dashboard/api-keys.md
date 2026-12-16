---
title: "AI agents, API keys and webhooks"
description: "Connect an AI assistant such as Claude or ChatGPT, create keys for other tools, and get notified when posts publish or fail."
---

## Overview

The **AI agents** page has three tabs: connected agents, API keys and webhooks. These belong to your **personal** account, not a team. Posts made with them go to your personal workspace.

## Connect an AI agent

1. Open **AI agents** and click **Connect an agent**.
2. Pick your tool (ChatGPT, Claude, Cursor, Claude Code or another) and follow the steps shown.
3. Connected agents appear with how they connect, how many posts they made and when they were last active. **Disconnect** or **Revoke** removes access.

Drafts from an agent wait under **Needs review** in [Posts](/docs/dashboard/posts).

## API keys

A key lets another tool use your account. Treat it like a password.

1. On the API keys tab, create a key with a name and an expiry (never, 30 days, 90 days or 1 year).
2. Copy it now. It is shown **once**.
3. Later you can rename, regenerate or revoke it. You can have up to 25 active keys.

## Webhooks

A webhook sends a message to another service when a post is **published**, **failed**, **scheduled** or **deleted**.

1. On the Webhooks tab, add a public address that starts with https and pick the events.
2. Copy the signing secret. It is shown once.
3. Use **Send test** to check it. You can pause, resume or edit it, and see recent deliveries (each is tried up to 3 times).

You can have up to 20.
