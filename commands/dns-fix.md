---
description: Get exact DNS records and click-by-click steps for a domain's DNS host to fix SPF, DKIM, DMARC, www or HTTPS issues, then re-check
argument-hint: <domain> [issue, e.g. "dmarc" or "emails going to spam"]
---

Use the dns-fix-pack skill for: $ARGUMENTS

Run `audit_domain` on the domain, give the exact record cards and the click path for its detected DNS host, and finish with how to re-verify using `audit_domain`.
