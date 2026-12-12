---
name: dns-fix-pack
description: Use when the user needs to actually fix a DNS, email-authentication or HTTPS problem on a domain (add or correct SPF, DMARC, DKIM, MX, a www CNAME, or turn on HTTPS redirects) and wants exact records plus click-by-click steps for their DNS host, such as GoDaddy, Cloudflare, WordPress.com, Hostinger, Squarespace, Wix, Namecheap or Network Solutions, followed by a re-check.
---

# DNS fix pack

Give exact, copy-paste records and click-by-click steps for the domain's real DNS host, then verify.

## Steps
1. Call `audit_domain` (or `check_email_setup` for email-only questions) to get the current state, `dns_host`, `mail_provider` and each finding's `fix` ({ type, host, value }).
2. For each fix, show a record card:

   | Type | Host / Name | Value | TTL |
   |---|---|---|---|
   | TXT | _dmarc | v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com | Auto / 1 hour |

   - Use `@` for the root domain. Some hosts want the bare name (`_dmarc`), some the full name (`_dmarc.example.com`); say which for this host.
   - **Never create a second SPF record.** If one exists, edit it and merge the new `include:` into it. There must be exactly one `v=spf1` TXT record.
   - DKIM records come from the mail provider's admin console (Google Workspace: Admin console > Apps > Google Workspace > Gmail > Authenticate email; Microsoft 365: Defender portal > Email authentication settings > DKIM). Do not invent DKIM key values.
   - Start DMARC at `p=none` with a report address if the domain sends mail, and recommend moving to `p=quarantine` after reviewing reports for 2-4 weeks. For domains that send no mail, `v=DMARC1; p=reject;` is correct.
3. Give the click path for the detected `dns_host`:
   - **GoDaddy:** My Products > Domains > (domain) > DNS > Manage DNS > Add New Record.
   - **Cloudflare:** dashboard > (domain) > DNS > Records > Add record. For HTTPS: SSL/TLS > Edge Certificates > Always Use HTTPS. Leave mail-related records "DNS only" (grey cloud).
   - **WordPress.com:** Upgrades > Domains > (domain) > DNS records > Manage > Add a record.
   - **Hostinger:** hPanel > Domains > (domain) > DNS / Nameservers > Manage DNS records.
   - **Squarespace:** Settings > Domains > (domain) > DNS > DNS Settings > Add record (Custom records).
   - **Wix:** Domains > (domain) > ... (Domain actions) > Manage DNS records > + Add record.
   - **Namecheap:** Domain List > Manage > Advanced DNS > Add New Record (TXT records also live here; email forwarding settings are under "Mail settings").
   - **Network Solutions:** Account Manager > My Domain Names > (domain) > Manage > Advanced Tools > Advanced DNS Records > Manage.
   - **Other or unknown:** say the records are edited wherever the domain's nameservers point (show the NS from the audit) and give the generic record card.
   If the host's menus may have changed, say "menu names can vary slightly".
4. **Re-verify.** Tell the user DNS changes usually appear within minutes to a few hours, then call `audit_domain` again and confirm the finding is gone. If it is still there, compare the live record value to the intended one character by character.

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
