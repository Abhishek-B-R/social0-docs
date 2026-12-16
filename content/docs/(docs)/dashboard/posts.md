---
title: "Posts"
description: "See all your Social0 posts in one list, split into drafts, scheduled and published, then open any post to edit, retry, delete or post it again."
---

## Overview

The Posts page is your list of everything you’ve created: drafts, scheduled posts, and published posts. You can filter by platform or time, sort by newest or oldest, and open any post to view it, edit it, publish it, or retry if it failed.

Posts follow the **active workspace**. In a team (`/dashboard/teams/:teamId/posts`), you see that workspace’s posts; they use the **team owner’s** plan and connections. Switch with the workspace switcher — see [Teams & Workspaces](/docs/dashboard/teams).

## How to open Posts

1. In the Dashboard, open the sidebar or menu.
2. Click **Posts**.

You’ll see a list (or grid) of post cards. Each shows a preview of the content, which platforms it’s for, and its status (Draft, Scheduled, Published, Failed, etc.).

## What you can do

- **Open a post** - Click a post to see the full content, media, and status per platform. From there you can edit, retry, or delete. Use **Show analytics** to load metrics for that post. See [Post detail](/docs/dashboard/posts/%5Bid%5D).
- **Filter** - Filter by platform (e.g. only Twitter) or by time (e.g. this week). Use the filter controls at the top.
- **Sort** - Sort by newest or oldest using the sort option.
- **Create a new post** - Use the “Create post” or “Composer” button to start a new one.

## Statuses you’ll see

- **Draft** - Not published or scheduled yet. You can edit and then publish or schedule.
- **Scheduled** - Has a date and time; Social0 will publish it then.
- **Queued** - Scheduled and assigned to a queue slot. It will go out in that time window.
- **Published** - Successfully sent to all selected platforms.
- **Partial** - Sent to some platforms; one or more failed. You can open the post and retry the failed ones.
- **Failed** - Didn’t go out (e.g. payment required, connection issue). Fix the issue (e.g. upgrade, reconnect account) and retry from the post.

## Tips

- If you see a banner like “Some posts failed because your trial ended,” go to **Billing** to upgrade, then retry the failed posts from this list.
- After publishing to TikTok, it may take a few minutes for the post to appear on TikTok. That’s normal.
- **Partial** status means some platforms succeeded and some failed — open the post to see per-platform errors and retry.
- Need an agent to post? Use the [`social0` CLI](/docs/cli) whenever it has a shell. Use [MCP](/docs/mcp) only if there is no shell.

## Common questions

**Q: How do I edit a scheduled post?**  
A: Open the post from the list. Use **Edit** to change the content or the scheduled time.

**Q: Can I cancel a scheduled post?**  
A: Yes. Open the post and delete it, or remove the schedule so it becomes a draft.

**Q: One platform failed. Can I retry just that one?**  
A: Open the post. You’ll see which platforms succeeded and which failed. Use **Retry** to send again to the failed ones.
