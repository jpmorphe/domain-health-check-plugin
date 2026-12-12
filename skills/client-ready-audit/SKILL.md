---
name: client-ready-audit
description: Use when the user wants a non-technical, client-ready summary of one domain's website, SSL, DNS and email health, for example to send to a client or prospect, explain "is my website and email set up right?", or turn a technical domain check into a one-page report with business impact first and clear next steps.
---

# Client-ready audit

Produce a one-page summary a business owner can read in two minutes and act on.

## Steps
1. Call `audit_domain` with the domain. If `priority` is `skip` because the domain is parked or does not exist, say that plainly and stop.
2. Write the summary in this exact shape:

   **Domain Health Summary: <domain>** (checked <today's date>)

   **Overall:** one sentence in plain English (use the tool's `summary` as the source, rewritten for a non-technical reader).

   **What's working:** 2-4 short bullets (for example valid SSL certificate with N days left, domain registered until <date>, email provider detected).

   **Top issues (max 3, most important first):** for each one:
   - **What it means for the business** (the `business_impact`), first and in plain words.
   - **What to do:** one exact next step, naming who does it (the DNS host from `dns_host`, the mail provider from `mail_provider`, the web host, or the registrar).
   - Include the exact record from `fix` (type, host, value) in a code block when there is one.

   **Next steps:** a numbered list of 1-3 actions in order, plus "re-check with audit_domain after the change (DNS changes can take up to a few hours)".
3. Leave out `info` findings unless there are no warnings or critical ones. Never list more than 3 issues; mention that minor items exist if you dropped some.
4. No jargon without a one-line explanation (for example "DMARC: a DNS record that tells inboxes how to treat mail pretending to be you").

## Accuracy rules (never break these)
- Only state what the tool output says. Quote record values exactly; never invent DNS records, selectors, registrars or dates.
- HTTP 401, 403 or 429 on a link means the site blocks automated checkers. Never call it broken.
- Missing security headers are hardening gaps, not a breach. Never say a site is "hacked", "compromised" or "unsafe to visit" because of headers.
- A domain with Null MX plus `v=spf1 -all` is correctly locked against email. Do not report it as broken email.
- Forwarding-only mail (for example Namecheap eforward, ImprovMX, Cloudflare Email Routing) does not need DKIM for receiving. Do not flag it.
- Respect each finding's `confidence`. For `medium` or `low`, say "appears" or "could not confirm", not "is".
- If a check returned an error or timed out, say it could not be checked. Do not guess the result.
- A homepage that returns 401, 403 or 429, or an http-to-https redirect the tool reports as unknown (`null`), means bot protection or a login wall, not an outage. Never call the site "down" or "broken"; say the automated check was blocked and suggest opening it in a browser.
- `priority` (high / medium / low / skip) is an internal ranking for the user. Never show priority labels, scores or "skip" wording to a business owner or put them in client-facing text.
- Any `rua=mailto:dmarc-reports@<domain>` value is a placeholder: tell the user to replace it with a real mailbox they monitor (or a DMARC reporting service address) before publishing.
