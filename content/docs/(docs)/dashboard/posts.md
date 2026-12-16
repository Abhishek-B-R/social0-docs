---
title: "Posts"
description: "Find drafts, scheduled, published and failed posts, act on several at once, and understand what each status means."
---

## Overview

**Posts** lists everything in the current workspace. Use the tabs **All**, **Drafts**, **Needs review**, **Scheduled**, **Published** and **Failed**. **Needs review** holds drafts made by an AI agent or the API.

## Find a post

Search, or filter by network, account, source and date. Sort newest or oldest, and switch between **Table** and **Cards**.

## Act on posts

Each post's menu offers what fits its status: open, view on the network, edit, schedule, publish now, reschedule, move to drafts, post again, retry, duplicate and delete. Select several posts to schedule, reschedule, move to drafts, duplicate or delete them together. **Import** opens [Bulk import](/docs/dashboard/bulk-tools).

Deleting cannot be undone. Posts already live stay on the networks.

## When publishing fails or is interrupted

Each account is tracked separately, so one can fail while others succeed. Retrying only touches the failed accounts.

| What you see | What to do |
| ------------ | ---------- |
| The sign-in expired | **Reconnect & retry** |
| The network rejected this post | Edit the post for that network |
| Blocked by your plan | **Upgrade** |
| The network did not accept it this time | **Retry** |
| The network **may already have this post** | Open the network and check first. Retry only if the post is not there |

The last one means publishing was interrupted before the network confirmed. Social0 does not retry it on its own, so you do not get a duplicate. A post stuck in **Publishing** for more than 15 minutes is shown as failed with a retry option. A post can also return to **Publishing** while Social0 waits out a network's rate limit.

## Related

- [Post detail](/docs/dashboard/posts/%5Bid%5D)
