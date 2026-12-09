---
tags: [cs-learn, sentry, monitoring, security]
date: 2026-12-09
status: research
---

# CS Learn - Sentry

Trello card: "Sentry: explore how the sponsored plan can help the platform" (Gustavo + Aymeric, due 12/16, M0 Security list).

## The card

- On 12/4 Sentry put our CS Learn organization (cs-learn.sentry.io) on its Sponsored Business plan at no cost (list price about $80/month). Nobody has decided how to use it yet.
- Ask: explore how Sentry could help the platform, then leave a short write-up as a comment on the card with what we'd set up and why. "We only need a little of it" is a fine answer.
- Starting questions:
  - What breaks today that we'd want to hear about sooner?
  - Which parts gain most: the web app, Supabase functions, or ingestion jobs?
  - What does the plan actually include? (Subscription page in Sentry settings.)
- Guardrails:
  - No student data in Sentry: scrub emails, names, quiz answers, tokens.
  - Stay inside the quota so we're never billed. The card says "free plan's quota", but we're on the Business plan; it most likely means never going over the sponsored plan's quota.
- Working example: P4L already runs Sentry (Compeau Lab org, project P4L-BACKEND), which caught P4L's 12/2 backend hang.

## What Sentry is

A hosted service that watches a running app and reports when something goes wrong, with enough detail to fix it. This is from general knowledge; what the sponsored plan includes is not checked yet.

| Feature | What it does | Fit for CS Learn |
|---|---|---|
| Error monitoring | Captures unhandled errors in the browser and on the server, with stack trace, page, release and number of users hit. Groups repeats into one issue; alerts by email or Slack. | High. Today a failed grading call, LTI launch or upload only shows up if a student complains. |
| Tracing (performance) | Times each request and its database and API calls; finds slow pages and slow queries. | Medium. Shows where the AI grader and ingestion are slow. Sampled, which helps stay in quota. |
| Cron / job monitors | Alerts when a scheduled job doesn't run, fails or runs too long. | Medium. Ingestion runs; would have flagged the runaway job behind the $300 ingestion cost. |
| Uptime monitoring | Checks a URL from outside and alerts when it's down. | High and cheap, for learn.cs.cmu.edu and the API. |
| Releases and source maps | Ties errors to a deploy; shows original TypeScript lines instead of minified code. | High. Fits the Vercel staging and production setup. |
| Session replay | Records what the user saw before an error. | Risky: would capture quiz answers and names. Leave off, or mask all text. |
| Logs and user feedback | Structured logs, and a "report a problem" widget. | Optional, later. |

## How it would connect

- Sentry's Next.js package covers the browser, server and edge code. Read the Next.js docs in `node_modules/next/dist/docs/` before wiring it in (our Next.js version has breaking changes).
- Supabase database errors only reach Sentry when our server code reports them.
- Privacy, in three places: don't send personal data by default; scrub events in code before they're sent; turn on Sentry's server-side scrubbing rules. Needs a test that quiz answers never end up in error messages.

## Likely recommendation

Error monitoring, releases, uptime checks and monitors for ingestion jobs. Tracing at a low sample rate. No session replay.

## Next steps

1. Check the plan's actual limits on the Subscription page (events, traces, monitors, data retention).
2. Look at how P4L-BACKEND is set up, as the card suggests.
3. Write the card comment: what to set up, why, and how we stay inside the quota and keep student data out.
