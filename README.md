# Domain Health Check (Claude plugin)

Live, read-only checks of any business domain from inside Claude: website and HTTPS redirect, SSL certificate, DNS records and domain registration expiry, email authentication (SPF with the real 10-lookup count, DKIM, DMARC), and broken visitor links. The plugin pairs the public Domain Health Check MCP server (`https://domainhealth.cal6ix.com/mcp`, no sign-in) with three skills that turn raw results into finished work:

- **prospect-hit-list**: paste up to 10 domains; get them ranked by real problems, parked domains skipped, with a short outreach note and exact fix for each.
- **client-ready-audit**: a one-page, plain-English summary for a business owner (max 3 issues, business impact first, exact next steps).
- **dns-fix-pack**: copy-paste records plus click-by-click steps for GoDaddy, Cloudflare, WordPress.com, Hostinger, Squarespace, Wix, Namecheap and Network Solutions, then a re-check.

Slash commands: `/prospect-scan` and `/dns-fix`.

## Install
In Claude Code (replace `<owner>/<repo>` with this repository once it is published):

```
/plugin marketplace add <owner>/<repo>
/plugin install domain-health-check@cal6ix
```

Or add only the server as a connector: `https://domainhealth.cal6ix.com/mcp` (Streamable HTTP, no authentication).

## Try it
> Here are five local businesses from last night's chamber mixer: edrobleslaw.com, bayareadentalcare.com, shimmysway.com, cal6ix.com, example.com. Which ones have real email, SSL or domain-expiry problems, and what exactly would fix each one?

> Write a client-ready summary of example.com's website and email setup.

> /dns-fix example.com dmarc

## Tools provided by the server
`check_website`, `check_ssl`, `check_dns`, `check_email_setup`, `check_links`, `audit_domain`, `scan_prospect_domains`. All are read-only. Documentation: https://domainhealth.cal6ix.com/docs · Privacy: https://domainhealth.cal6ix.com/privacy · Support: jp@cal6ix.com

Not affiliated with Anthropic.

## License
MIT, see [LICENSE](LICENSE).
