---
title: "Post to X through your own X app"
description: "Agency plan: connect X accounts through your own X developer app, so X bills your app directly and Social0's X limits don't apply. Setup takes about 10 minutes."
---

## Overview

By default, Social0 posts to X through **Social0's own X app**. That works for almost everyone, and you don't need to do anything.

On the **Agency** plan you can instead connect X accounts through **your own X developer app**. Use it when:

- you post to X a lot, or post many links, and want no Social0 X limits on those accounts
- you want X to bill you directly for your X usage

What changes for accounts connected through your app:

- **X bills your app** (pay per use, from your X API credits) for every post, upload and read. Social0 doesn't charge for X usage on these accounts.
- **Social0's X limits don't apply.** A safety limit of 300 X posts a day per Social0 user stays on, so a mistake can't drain your credits.
- Everything else works the same: scheduling, threads, images, videos, the queue, the API, the CLI and MCP.

You can switch any account back to Social0's X app at any time.

**You need:** a Social0 Agency plan, an X account, and a payment method for X API credits. Only Owners and Admins of a workspace can set this up.

## Step 1: Create an app in the X Developer Console

1. Go to [console.x.com](https://console.x.com) and sign in with your X account. If it's your first time, accept the developer terms.
2. Open **Apps** in the left menu and click **Create app**.
3. Give it a name (for example "My Agency Social0").
4. Under **API access**, keep **Pay Per Use** ticked and pick **Production**.
5. Click **Create**.

If you already have an X app, you can use it instead. Skip to step 2.

## Step 2: Add X API credits

X charges your app for every call, so the app needs credits before it can post.

1. In the console, open **Billing** → **Credits**.
2. Buy credits. Start small; you can top up any time.

See X's current prices on the [X API pricing page](https://docs.x.com/x-api/getting-started/pricing). If your credits run out, Social0 pauses posting through your app and emails you (see [Troubleshooting](#troubleshooting)).

## Step 3: Set up sign-in for your app

1. In **Apps**, open your app and click **Settings** (top right).
2. Under **App permissions**, choose **Read and write and Direct message**. Social0 asks for DM access so the Inbox works for these accounts.
3. Under **Type of app**, choose **Web app, automated app or bot**.
4. Under **Callback URI / redirect URL**, paste exactly:

   ```
   https://api.social0.app/api/connect/twitter_x/oauth2/callback
   ```

   You can also copy it from the setup guide inside Social0.
5. Under **Website URL**, enter your website (any site you own works).
6. Click **Save changes**.

## Step 4: Copy your OAuth 2.0 keys

1. Open your app and go to the **Keys & Tokens** tab.
2. Find the **OAuth 2.0 keys** section.
3. Copy the **Client ID**.
4. Copy the **Client Secret**. If it's hidden, click **Rotate** to get a new one, and copy it straight away; X shows it only once.

Use the **OAuth 2.0** keys only. You don't need the Bearer Token, the OAuth 1.0a Consumer Key or any Access Token.

## Step 5: Save the keys in Social0

1. In Social0, go to **Accounts** → **Connect account** → **X**.
2. Click **Advanced: post through your own X developer app**.
3. Paste the **Client ID** and **Client Secret**, give it a name if you like, and click **Save keys**.

Social0 checks the keys with X right away. If X rejects them, you'll see why, and nothing is saved.

## Step 6: Connect your X account through your app

1. Make sure you're signed in to x.com with the X account you want to connect.
2. Click **Connect through my X app**.
3. X shows your app's name and a **Sensitive permissions requested** box. This appears because of DM access. Tick **I trust this app** and click **Authorize app**.
4. You're back in Social0 and the account shows in your list.

Repeat for each X account. One X app can serve all your X accounts.

**Already have the account connected?** Open it in **Accounts**, click **Advanced: post through your own X developer app**, then **Reconnect through my app**. Its scheduled posts stay scheduled.

## Check it works

Open the account in **Accounts**. Under **Use your own X app** it says **This account posts through your own X app**, and the status shows **Active**. Your next post to that account goes through your app, and it shows up under **Usage** in the X console.

## Manage your X app

Open any X account in **Accounts** and expand **Advanced: post through your own X developer app**.

- **Update keys**: paste new keys after you rotate the secret in X. Accounts stay connected.
- **Reconnect**: sign the account in to X again through your app.
- **Switch back to Social0's X app**: the account posts through Social0's app again, and Social0's X limits apply again. Scheduled posts stay scheduled.
- **Remove**: deletes your keys from Social0. Switch every account using the app back first (or disconnect them).

## Troubleshooting

When your app can't post, Social0 pauses posting through it, shows a banner on the account and emails you. Fix the cause, then click **Retry**.

| What you see | What it means | What to do |
| --- | --- | --- |
| **Keys rejected** | X doesn't accept the Client ID or Client Secret. | Copy the OAuth 2.0 keys again (step 4) and click **Update keys**. |
| **Out of credits** | Your app's X API credits ran out. | Add credits in the X console (step 2), then click **Retry**. |
| **Revoked** | X suspended your app or removed its access. | Check your app at console.x.com, then click **Retry**. |
| "Daily limit for posting to X through your own X app reached" | You hit the safety limit of 300 X posts in 24 hours. | Wait a while, then retry the failed posts. The limit counts the last 24 hours. |
| X says the callback URL isn't approved | The redirect URL in step 3 doesn't match. | Paste the exact URL from step 3 and save. |
| "X needs you to reconnect this account through your X app" | X ended the sign-in (for example after you revoked access on x.com). | Click **Reconnect**. |

## Common questions

**Q: Do I need this?**
A: Most people don't. Use it if you post to X a lot, post many links, or want X to bill you directly.

**Q: Is my Client Secret safe?**
A: Social0 stores it encrypted and never shows it again; you only see the last 4 characters of your key. You can rotate it in X and click **Update keys** any time.

**Q: Does this follow X's rules?**
A: Yes. You use your own developer app, X's official sign-in (OAuth 2.0) and the official X API, and X bills your app for what it uses. You're responsible for following the [X Developer Agreement and Policy](https://docs.x.com/developer-terms) for your app.

**Q: Can my team use it?**
A: Yes. Owners and Admins set it up. Posts to an account connected through your app go through your app, whoever sends them.

**Q: Do I need one X app per X account?**
A: No. One X app can serve all the X accounts you connect through it.
