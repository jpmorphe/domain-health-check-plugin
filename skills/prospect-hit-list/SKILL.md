---
name: prospect-hit-list
description: Use when the user pastes or lists several business domains or websites (a prospect list, a chamber of commerce or networking-mixer list, a spreadsheet column of client sites) and wants to know which ones have real website, SSL, domain-expiry or email-deliverability problems worth reaching out about, or asks to find local businesses with broken email, expiring domains or SSL issues. Ranks the domains, skips parked ones, and drafts a short personalized outreach note with the exact fix for each business's DNS host.
---

# Prospect hit list

Turn a list of business domains into a ranked list of who has real, fixable problems, with a short, honest outreach note for each one worth contacting.

## Steps
1. **Collect domains.** Pull every domain or URL out of the user's message or file. Strip paths and emails down to the domain. If there are more than 10, process them in batches of 10 and say so.
2. **Scan.** Call `scan_domains` with the list. It returns results already sorted by `priority` (high, medium, low, skip), plus any `rejected` inputs and any `timed_out` domains (re-run those one at a time with `audit_domain`).
3. **Show the ranked table first**, one row per domain:

   | Rank | Domain | Priority | Top issue (plain English) | DNS host | Email provider |
   |---|---|---|---|---|---|

   - Put `skip` domains (parked, for sale, no active site or email) in a separate short "Skipped" list with the reason. Never pitch a parked domain.
   - List `rejected` inputs with the reason, in one line.
4. **For each high or medium domain**, draft a short outreach note (under 120 words) that:
   - names the business's single most important finding in plain English, with its business impact (for example "mail from your domain is more likely to land in spam"),
   - gives the exact fix from the finding's `fix` field, adapted to the domain's `dns_host` (for click-by-click steps, use the dns-fix-pack skill),
   - offers to help, with no pressure, no fear language and no claims beyond the evidence.
   If the user wants more detail on one domain, call `audit_domain` for it.
5. **Close with a reminder** about outreach rules (below) and offer to write the full client summary (client-ready-audit skill) for any domain.

## Outreach compliance reminder (include it once, briefly)
Commercial email in the US must follow CAN-SPAM: a truthful subject line and sender, a real postal address, and a clear way to opt out that is honored within 10 business days. Other countries (for example Canada's CASL and the EU/UK under GDPR and PECR) can require prior consent. Only contact businesses at addresses they publish for business enquiries.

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
