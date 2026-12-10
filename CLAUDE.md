# Sportivity Consultants Website — Project Brief

This file gives any Claude Code session the full context for this project. Read it before making changes.

## What this is

The marketing site for Sportivity Consultants, run by Andy Heald (leadership consultant, keynote speaker, UA92 lecturer, Greater Manchester). The site was migrated off Wix and is now self-built and self-hosted.

- Live site: https://www.sportivityconsultants.com
- Apex (https://sportivityconsultants.com) redirects to the www version
- Both are live with SSL

## Tech stack

- **Astro** (built from the official blog template) — static site generator
- **GitHub** for version control — user `Healdy26`
- **Cloudflare Pages** for hosting — auto-deploys on every push to `master`
- **GitHub Pages** serves a tiny redirect site for the apex domain
- **Wix** still holds the domain registration and DNS (Wix won't allow nameserver changes for Wix-bought domains)
- **Formspree** powers the contact form
- **HubSpot** (free) powers the newsletter — signup form + subscriber list
- **Calendly** powers booking: https://calendly.com/andy-sportivityconsultants/30min

## Repos and local paths

- Main site repo: https://github.com/Healdy26/sportivity-site — branch `master`
- Redirect repo: https://github.com/Healdy26/sportivity-redirect — branch `master`
- Local main site: `/Users/user/Documents/sportivity-site`
- Local redirect: `/Users/user/Documents/sportivity-redirect`
- Dev server: `npm run dev` then open http://localhost:4321

## Deploy workflow

After editing files:

```
cd ~/Documents/sportivity-site
git add .
git commit -m "describe the change"
git push
```

Cloudflare auto-deploys to www.sportivityconsultants.com in about 90 seconds. There is no separate build step to run by hand.

**This repo is public.** `git add .` commits every untracked file sitting in the folder, and the push puts it on GitHub where anyone can read it, whether or not the site links to it. Run `git status` first and only commit what belongs in public.

## Brand

- Accent red: `#DC2626`. Dark red: `#991B1B`. Near-black: `#111`. White.
- Logo lives at `public/logo.png` (red mark on transparent background).
- The footer uses a white version of the logo via CSS `filter: brightness(0) invert(1)` so it shows against the dark background. Do not swap the file for a white one, the filter handles it.
- Tagline: "Creating Exceptional Leaders for Smarter Businesses and a Healthier, Happier World"
- Three pillars: Better Leaders / Smarter Businesses / Healthier, Happier World
- Six services: Leadership Development & Executive Coaching; Strategic Consultancy & Organisational Development; Quality Assurance & Governance; Workforce Development & Qualifications; Bid Strategy & Growth Support; Digital Skills, Innovation & Future Readiness

## Contact details (used in header, footer, contact page)

- Email: andy@sportivityconsultants.com
- Phone: 07920 008 421
- Location line: Greater Manchester · Operating nationally
- LinkedIn: https://www.linkedin.com/in/andy-heald-sportivity/
- Booking link: https://calendly.com/andy-sportivityconsultants/30min

## File structure (the parts that matter)

```
sportivity-site/
├── public/
│   └── logo.png              static files served at the root, e.g. /logo.png
├── src/
│   ├── consts.ts             SITE_TITLE and SITE_DESCRIPTION
│   ├── content.config.ts     blog loader — base path is ./src/blog
│   ├── styles/global.css     site-wide CSS, design tokens, mobile rules
│   ├── assets/               images referenced by blog posts (Astro optimises these)
│   ├── blog/                 one .md file per blog post
│   ├── components/           Header, Footer, BaseHead, FormattedDate, HeaderLink, Newsletter (subscribe band)
│   ├── layouts/BlogPost.astro
│   └── pages/
│       ├── index.astro       homepage
│       ├── about.astro
│       ├── services.astro
│       ├── contact.astro     Formspree form
│       ├── newsletter.astro  /newsletter — hosts the HubSpot signup form
│       └── blog/             index.astro and [...slug].astro
```

## How to add a blog post

Create a new `.md` file in `src/blog/`. Frontmatter format:

```
---
title: 'Your title'
description: "One line summary."
pubDate: 'Dec 17 2025'
heroImage: '../assets/your-hero-image.jpg'
---
```

Then write the body in markdown. Save the hero image into `src/assets/` with a matching filename. For images inside the body, also put them in `src/assets/` and reference them as `![alt text](../assets/your-image.jpg)`.

## Gotchas learned the hard way

- **Images split two ways.** Blog hero and in-body images go in `src/assets/` (Astro's image pipeline optimises them, referenced with `../assets/...`). Static files like the logo go in `public/` and are served from the root (`/logo.png`). Putting a logo in `src/` and linking `/src/...` works in dev but breaks once deployed.
- **content.config.ts loader path is `./src/blog`.** The template ships pointing at `./src/content/blog`, which is wrong for this setup.
- **Restart the dev server after changing `content.config.ts`** (Ctrl+C, then `npm run dev`). Style changes sometimes need it too if they look stale.
- **`global.css` already has a `box-sizing: border-box` reset and `overflow-x: hidden` on html/body.** These fix mobile button overflow and a stray horizontal scroll. Keep them.
- **Headings scale down on mobile** in the `@media (max-width: 720px)` block in global.css. If a heading looks huge on a phone, adjust there.
- **A future-dated post does NOT publish itself.** `src/pages/blog/index.astro` and `src/pages/rss.xml.js` both filter out posts whose `pubDate` is still in the future. That filter runs at BUILD time, and Cloudflare Pages only builds when something is pushed. So a post dated Friday appears the next time the site gets built, not on the Friday. In August 2026 this froze the live blog on 21 Aug for a fortnight while five committed posts sat invisible. `.github/workflows/friday-rebuild.yml` now triggers a build every Friday at 07:00 UTC to release that week's post. If a post needs to go out early, run that workflow by hand from the Actions tab, or just push anything.

## DNS — do not touch

These records live in Wix DNS and keep the site and email working:

- `www` CNAME → `sportivity-site.pages.dev` (this is what makes the main site load)
- Apex A records → GitHub Pages IPs `185.199.108.153`, `.109.153`, `.110.153`, `.111.153` (the redirect)
- MX → `aspmx.l.google.com` (Google Workspace email)
- SPF and Google verification TXT records (email + verification)
- Nameservers are locked by Wix and cannot be changed

## Newsletter (Substack — "The Monthly Edge")

A monthly email newsletter aimed at SME owners and directors. Themes: productivity, mental focus, clarity, performing in meetings, better leadership, leadership models and frameworks, theoretical edges, practical AI tips, and sector news (sport/physical activity, education, leadership). Format is shifting to screenshot-led how-to guides (see `newsletter-drafts/how-to-newsletter-template.md`).

- **Platform: Substack** at `sportivityconsultants.substack.com` (publication "The Monthly Edge"). This is where Andy writes and sends. Free tier for now; paid comes later with the LMS.
- **Signup form** is the Substack embed (`sportivityconsultants.substack.com/embed`), hosted on `/newsletter` via an iframe. The embed URL is a constant at the top of `src/pages/newsletter.astro`.
- **`src/components/Newsletter.astro`** is a call-to-action band ("The Monthly Edge / Sharper leadership, once a month") with a **Subscribe** button linking to `/newsletter`. It appears on the homepage, the blog index, and the end of every blog post (via `BlogPost.astro`).
- **HubSpot is the CRM of record, not the signup form anymore.** Keep the contact list synced by exporting the Substack subscriber CSV monthly and importing to HubSpot. Formspree stays as the contact form. Don't merge the three.
- **GDPR / unsubscribe**: handled by Substack.
- **Monthly draft**: a scheduled Claude task (`sportivity-monthly-newsletter`) runs on the 1st of each month at 09:00, drafts the newsletter in Andy's voice, saves it to `newsletter-drafts/`, and notifies him. It drafts only — Andy reviews and sends from Substack. This task lives in Claude's scheduled tasks, not in the repo.

## Weekly blog ("published every Friday")

A weekly blog post, separate from the monthly newsletter. Published every Friday. Posts live in `src/blog/` (see "How to add a blog post" above).

- **Weekly draft**: a scheduled Claude task (`sportivity-weekly-blog`) runs every **Wednesday at 09:00**. It reads existing posts to avoid repeats, suggests 3 to 4 blog ideas for the week, writes ONE full post from the strongest idea in Andy's voice, and notifies him. This task lives in Claude's scheduled tasks, not in the repo.
- **The task publishes it itself.** The post goes straight into `src/blog/`, gets committed and pushed. Andy does not want to be the bottleneck moving files around. A future-dated post stays invisible on the live site until the Friday rebuild releases it, so pushing early is safe and he has until that Friday to change or pull anything. Only the Substack version stays in `blog-drafts/`, because publishing to Substack needs his login.

### Every post ships with an image. Generate it, never comment it out.

**Rule: no post goes live bare.** Andy checks the live blog and a post with no image looks half finished. The whole point of the weekly post is to pull people to the site, and a bare post does not get shared.

A `heroImage` line pointing at a file that is **not** in `src/assets/` is a hard build failure, which kills the Friday rebuild and that week's release. The old workaround was to write the line commented out and let Andy uncomment it later. **That was wrong and has been removed.** Nobody ever went back and uncommented them, so five posts published with no image (`whose-monkey-is-it`, `somebody-said-your-name`, `promote-what-you-cannot-describe`, `invoice-for-a-conversation`, `practise-on-somebody-elses-business`). Fixed October 2026.

The fix is to generate a real image at publish time:

```
npm run hero -- <slug>          # reads the title from src/blog/<slug>.md
npm run hero -- --all           # fill in anything missing
npm run hero:check              # fails if any post would publish bare
```

`scripts/hero-image.mjs` renders a branded 1200x630 title card (near-black, red accent rule, white logo, domain) straight from the post title, writes it to `src/assets/<slug>.png`, and sets the `heroImage` frontmatter live. The same size works as the social share card.

These are title cards, not photographs. Andy can swap any of them for a real photo whenever he has one: keep the filename and the frontmatter needs no change.

**Before pushing, always run both:**

```
npm run hero:check && npm run build
```

`heroImage` is still `z.optional(image())` in `src/content.config.ts` and every use is guarded, so the site tolerates a missing image. That is a safety net, not the plan.

## Roadmap / open items

- **CQI paid product (live).** The CQI framework (Continuous Quality Improvement / Coaching Quality Indicator) is Andy's sellable asset: a quality-assurance system for coaches, PE teaching and providers, mapped to CIMSPA standards and Ofsted, created by Andy across 2,000+ coaches. Sold via `src/pages/cqi.astro` (`/cqi`) — the "CQI Document Pack" at £250 one-off through a Stripe payment link. Delivery is **automated via Zapier**: Stripe payment → email with a private Drive/Dropbox download link (files stay OFF the public site — never put the paid PDFs in the repo or `public/`). Source materials: `~/Claude Cowork/Outputs/CQI-2026/`. CQI logo for Stripe: `brand-assets/cqi-logo.png`. Still to do: build the assessor training; the Zapier zap is set up in Andy's account, not the repo. Future: a members area / subscription for training + resources.
- **Leadership 360 appraisal app (in build, separate repo).** A custom 360-degree feedback web app, the first real product of the LMS. Lives in a SEPARATE project at `~/Documents/sportivity-360` (Next.js + Supabase + Stripe, to be hosted on a subdomain like `360.sportivityconsultants.com`), NOT in this repo. Pricing: £75 (1 person) / £199 (5) / £455 (10) / 10+ contact. Phase 1 done (DB schema + original 14-competency questionnaire seed + plan in that repo's `docs/`). The questionnaire is original Sportivity IP, modelled only on the structure of a sample (do NOT reuse the Promoting Excellence/ASDTi instrument). Sensitive data: aggregate-only reports, min 3 raters, UK/EU storage. Next: Andy creates Supabase/Stripe/Vercel accounts, then scaffold the app. **Free and discounted codes** are Stripe promotion codes, managed from that repo with `npm run promo` (dry run unless `--confirm`); see its README. Seats are granted from the list price before discount, so a 100% off code still gives the full tier.
- **Learner Management System (LMS) — the big play.** Andy is building towards an LMS hosting training and resources, sold as a subscription. CQI is the first product/module, not the end goal. The funnel: The Monthly Edge newsletter (free, top of funnel) builds the audience → CQI (£250 one-off) → LMS subscription (training + resources). Modelled on Ruben Hassid's approach (free how-to newsletter feeding paid products). Not started; CQI assessor training is the bridge to it.
- **Newsletter platform: now on Substack.** Writing/sending moved from HubSpot to Substack (`sportivityconsultants.substack.com`). The `/newsletter` page embeds the Substack form and the Subscribe buttons point there — done. HubSpot stays as the CRM of record (monthly CSV export from Substack → import to HubSpot). Format is shifting to Ruben-style screenshot-led how-to guides, each ending with a share + a CTA to the relevant paid product (`newsletter-drafts/how-to-newsletter-template.md`).
- **Header dropdown for Blog / Newsletter.** Andy wants the nav item to become a dropdown ("Blogs and Newsletters") rather than a single Blog link. Deferred for now.
- The template's placeholder `welcome.md` post can be deleted once enough real posts are live
- After the Wix registrar lock lifts (around August 2026), the domain could move to Cloudflare for cleaner DNS
- A leftover pending Cloudflare zone for the apex can be removed (harmless, just untidy)

## Voice for any written or on-site content

Andy's voice is warm, plain Northern English, story-led, never corporate. British spelling throughout (-ise, colour, organise). No em dashes. No corporate filler. Take a clear stance. Match the language of the audience.

**Before writing anything in Andy's voice, read his voice files.** They are the source of truth and override the summary above:

- `~/Claude Cowork/About Me/ai-context.md` — voice and judgment profile
- `~/Claude Cowork/About Me/anti-ai-writing.md` — banned words, phrases and structures
- `~/Claude Cowork/About Me/voice-profile.md` — the deep archive of his stories and beliefs

Check any draft before it goes anywhere:

```
npm run voice:check -- path/to/draft.md
```

It reads the rules live out of `anti-ai-writing.md`, so editing that file changes the check everywhere. Works on blog drafts, newsletter drafts and LinkedIn posts alike.

## LinkedIn posting

Posts go to Andy's personal LinkedIn feed through LinkedIn's official API. Setup and full notes: `scripts/linkedin/README.md`.

**When Andy says "post this on LinkedIn", this is the whole procedure.** It works from any session, task or directory, because everything routes through one queue.

```
cd ~/Documents/sportivity-site
npm run linkedin                  # what's waiting, numbered
npm run linkedin -- 2             # preview item 2, posts nothing
npm run linkedin -- 2 --confirm   # post item 2, archives it automatically
```

If he's pointing at something that isn't in the queue yet (an idea in chat, a draft in a file, a line from a routine's output), add it first, then post it:

```
printf '%s' "<the post text>" | npm run linkedin -- --add some-slug
printf '%s' "<the post text>" | npm run linkedin -- --add some-slug --now   # time-sensitive: jumps the queue
npm run linkedin -- --radar       # every radar draft from the last 7 days, deduped
npm run linkedin -- --drop 3      # take item 3 back out without posting it
```

**Daily and immediate content goes straight away.** Anything tied to today's news gets `--now` when added (radar items get it automatically), which marks it `"priority": "immediate"` in `queued.json`. The auto poster picks immediate items first, ahead of anything else waiting; evergreen content queues behind them, oldest first. If Andy hands over something time-sensitive in a session, don't just queue it: queue it with `--now`, then offer to post it there and then.

Everything that generates LinkedIn content writes into this queue: the daily content radar, the weekly blog task and the monthly newsletter task all drop their post in `linkedin-queue/ready/`. So most of the time the answer to "post this on LinkedIn" is already sitting there waiting. The one exception is Lane B, the drafts written from client work, which wait in `linkedin-queue/review/` until Andy approves them (see "The queue stays out of git" below).

**"Post this on LinkedIn" is permission for that specific post, and nothing else.** Preview it, show him the text, then post. Never post something he hasn't pointed at.

Direct file posting still works if you need it:

```
npm run linkedin:post -- <file>            # dry run
npm run linkedin:post -- <file> --confirm  # publishes
```

Rules that matter:

- **The voice check runs automatically and blocks the post if it fails**, even with `--confirm`. That is deliberate. Don't reach for `--skip-voice-check` to get past it; fix the writing instead.
- **Never promise a link that doesn't exist yet.** If a post says "link in the first comment", or sends people to The Monthly Edge, Sportivity 360 or CQI, that destination must be live and its URL attached before the post goes out:

  ```
  npm run linkedin -- 2 --link https://... --confirm
  ```

  The link check enforces this and blocks the post otherwise. A newsletter issue sitting in `newsletter-drafts/` is **not** published, and cross-posting it into `src/blog/` is the signal that it actually sent. If the issue isn't out, either publish it first and use its real URL, or cut the "go deeper" line. Don't queue a post whose payoff is two months away.
- **Always dry run first** and show Andy the output. Posting is public and irreversible.
- **Never post without Andy asking for that specific post to go out.** Drafting is not permission to publish.
- The subscribe link goes in the **first comment**, not the post body, because LinkedIn suppresses reach on posts with outbound links. The script can't post comments, so that stays manual.
- Company page posting is not possible here (needs LinkedIn partner approval). Personal profile only.
- The access token lasts 60 days. When it expires, `npm run linkedin:auth`.

### The queue stays out of git

This repo is public, so anything committed under `linkedin-queue/` can be read by anyone on GitHub. `.gitignore` ignores the whole folder (`linkedin-queue/*`). The only file in there that is tracked is `posted.json`, the ledger of what has already gone out.

- **Lane B drafts live in `linkedin-queue/review/`, and that folder is kept out of git.** Lane B is the Monday task `sportivity-linkedin-work-insights`, which drafts from the week's live client and project work. Nothing in `review/` is cleared for anyone to see until Andy has read it, because in his sectors the details can identify a client even with the name taken out. Never commit, push, queue or post a file from `review/`. Andy approves one by putting it in the queue himself:

  ```
  cat linkedin-queue/review/<file>.txt | npm run linkedin -- --add <slug>
  ```

- `ready/`, `queued.json`, `ideas-processed.json`, `posted/`, `dropped/` and `posted.log` are ignored as well. They are working state for a poster that only runs on Andy's Mac. No script or task reads them from git, and a post in `ready/` can still be edited or dropped before it goes out.
- **The queue only exists in the main checkout, `~/Documents/sportivity-site`.** A fresh clone or a git worktree has an empty queue, so run the `npm run linkedin` commands from the main checkout, and have tasks write to that path.
- A new folder under `linkedin-queue/` is ignored by default. Don't un-ignore anything in there, and don't swap the `linkedin-queue/*` rule for a list of folders, without asking Andy.
- Before trusting that a draft in `review/` is private, check it: `git check-ignore -v linkedin-queue/review/<file>.txt` should print the `linkedin-queue/*` rule, and `git ls-files linkedin-queue` should list `posted.json` and nothing else.
