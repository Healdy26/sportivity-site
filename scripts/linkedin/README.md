# Posting to LinkedIn

Posts text straight to Andy's personal LinkedIn feed using LinkedIn's official API. No third-party service, no browser automation, nothing that breaches LinkedIn's terms.

## What this does and doesn't do

**Does:** text posts to Andy's personal profile.

**Doesn't:** the Sportivity Consultants company page. Page posting needs LinkedIn's Community Management API, which is partner-approval only and normally refused for one-person operations. Keep the page manual, or use a scheduler for it.

**Doesn't:** images, or scheduling. Both are possible later. Images need an extra upload step; scheduling would need something to run the command at a set time, which the Mac can do with a scheduled task.

## One-time setup (about 20 minutes, and it has to be you)

Steps 1 to 4 involve logging in and granting access, so they're yours to do. Claude can't and shouldn't do them.

**1. Create the app**

Go to https://www.linkedin.com/developers/apps and click Create app.

- App name: anything, e.g. "Sportivity Posting"
- LinkedIn Page: the Sportivity Consultants page. LinkedIn requires an app to be attached to a page, and it'll ask you to verify you control it. That verification is a link you open as the page admin.
- Tick the legal agreement and create it.

**2. Add the two products**

On the app's **Products** tab, request:

- **Sign In with LinkedIn using OpenID Connect** (so the script can find your member ID)
- **Share on LinkedIn** (the actual posting permission)

Both are self-serve and usually available within a minute or two. Refresh the page until they show as added.

**3. Add the redirect URL**

On the **Auth** tab, under "Authorized redirect URLs for your app", add exactly:

```
http://localhost:8765/callback
```

**4. Hand over the credentials**

Still on the Auth tab you'll see Client ID and Primary Client Secret. Run:

```bash
npm run linkedin:setup
```

It asks for each one, you paste them in. The secret is hidden as you type. It writes `.env.linkedin` for you, gitignored and readable only by you. Don't paste the secret into a chat, including to Claude.

**5. Authorise**

```bash
npm run linkedin:auth
```

It prints a URL. Open it, approve the request, done. The token is saved to `.linkedin-token.json` (also gitignored).

## Posting: the queue

Everything waiting to go lives in `linkedin-queue/ready/`. The daily content radar, the weekly blog task and the monthly newsletter task all write their LinkedIn post there automatically, so it's usually already waiting.

```bash
npm run linkedin                  # list what's waiting, numbered, with voice-check status
npm run linkedin -- 2             # preview item 2, posts nothing
npm run linkedin -- 2 --confirm   # post item 2, then archive it
```

Adding something that isn't there yet:

```bash
npm run linkedin -- --radar        # every radar draft from the last 7 days, skipping any already queued
npm run linkedin -- --radar 2      # just the last 2 days
npm run linkedin -- --drop 3       # take item 3 back out (moves to linkedin-queue/dropped/)
printf '%s' "your post text" | npm run linkedin -- --add my-slug
```

Posted items move to `linkedin-queue/posted/` and get logged in `linkedin-queue/posted.log`, so the queue only ever shows what's still to go.

## What is and isn't in git

This repo is public. The whole of `linkedin-queue/` is gitignored (`linkedin-queue/*` in `.gitignore`), apart from `posted.json`, the ledger that stops anything going out twice. That covers `ready/`, `review/`, `posted/`, `dropped/`, `posted.log`, `queued.json` and `ideas-processed.json`, and any folder added later.

Nothing here reads the queue from git. Every script works on the files on disk, and the poster only runs on Andy's Mac, where the token is. So the queue lives in the main checkout at `~/Documents/sportivity-site` and nowhere else. A fresh clone or a git worktree starts with an empty one.

## Drafts waiting for approval: `linkedin-queue/review/`

Lane B (the Monday `sportivity-linkedin-work-insights` task) drafts posts from the week's live client and project work and saves them to `linkedin-queue/review/`. None of the scripts look in that folder, so nothing in it can post. It is kept out of git because the drafts are not cleared until Andy has read them.

Andy approves a draft by adding it to the queue himself:

```bash
cat linkedin-queue/review/<file>.txt | npm run linkedin -- --add <slug>
```

Nobody else moves a draft across, and nothing in `review/` gets committed.

## Posting: a specific file

Put the post in a plain text file, then:

```bash
npm run linkedin:post -- blog-drafts/linkedin/keegan.txt
```

That's a **dry run**. It prints the post exactly as it'll appear, with a character count, and stops. Nothing reaches LinkedIn.

When it looks right:

```bash
npm run linkedin:post -- blog-drafts/linkedin/keegan.txt --confirm
```

It prints the URL of the live post when it's done.

Options:

- `--confirm` actually publishes. Without it, nothing happens.
- `--connections-only` limits visibility to 1st-degree connections instead of public.
- `--link <url>` records the URL that goes in the first comment. Required for any post that promises one, see below.

## The link check

A post that says "link in the first comment", or points at The Monthly Edge, Sportivity 360 or CQI, will not publish unless a link is attached to it. The check lives in `link-check.mjs` and runs in `post.mjs` next to the voice check, so every route hits it.

This exists because of a real miss. The drama-triangle post went out on 1 September 2026 ending "I go deeper on this in The Monthly Edge. Link in the first comment." The issue it pointed at was written but unsent, sat behind two other unsent issues, so there was no link and none went in the comment. The draft it came from even said "do not post before Issue 6 sends", but that was prose in a markdown file and nothing enforced it.

Attach the link when you queue it, or later:

```
printf '%s' "<text>" | npm run linkedin -- --add my-slug --link https://...
npm run linkedin -- 2 --link https://...            # attach to something waiting
npm run linkedin -- 2 --link https://... --confirm  # attach and post
```

`npm run linkedin` marks blocked items **BLOCKED**. The auto poster skips them and moves down the queue rather than stopping. If the promise itself is wrong, take the line out of the post instead of forcing it through.

The right fix is nearly always to publish the thing first and then post with its real URL. Reaching for `--skip-link-check` puts you back where this started.

## The 60-day thing

Access tokens last 60 days. LinkedIn only gives the automatic refresh flow to approved Marketing Developer Platform partners, so a self-serve app can't renew silently. When it runs out, run `npm run linkedin:auth` again. The script warns you in the last week and tells you plainly when it's expired.

## Limits and gotchas

- 150 posts per member per day. Not a problem in practice.
- 3,000 character limit per post. The script checks before sending.
- Put your subscribe link in the **first comment**, not the post body. LinkedIn suppresses reach on posts containing outbound links. This script doesn't post comments, so that's a manual step, and it's worth doing.
- The script warns if it spots an em dash, since those aren't in Andy's voice.

## If something breaks

- **401** means the token expired. Run `npm run linkedin:auth`.
- **403 on the versioned API** is handled automatically, the script retries on the older UGC endpoint.
- **426 Upgrade Required** means the `LINKEDIN_VERSION` constant in `lib.mjs` is stale. Bump it to the current `YYYYMM`.
- **Posts come out with stray backslashes** would mean the escaping in `escapeCommentary` has drifted from what the API expects. Compare against the current Posts API docs.
