# The SelfHost Lab

A hands-on series by [Open Minds Club](https://openmindsclub.net) where we deploy open source alternatives to popular cloud services, live, together.

Each session: introduce a tool, explain why it matters, then deploy it from scratch using [Coolify](https://coolify.io).

---

## Why Self-Host?

Cloud services are not free. You pay with your data, your privacy, and your freedom to leave. Self-hosting puts you back in control: your server, your data, your rules. No payment barriers, no AI training on your content, no vendor lock-in.

This matters especially in Algeria, where international payment methods are limited and paid tiers are often out of reach. A cheap VPS sidesteps all of that.

---

## Sessions

| # | Topic | Replaces | Slides | Deployment |
|---|---|---|---|---|
| 1 | **Nextcloud** | Google Drive | [slides.md](session-01/slides.md) | [deployment.md](session-01/deployment.md) |
| 2 | **AFFiNE** | Notion + Miro | [slides.md](session-02/slides.md) | [deployment.md](session-02/deployment.md) |

---

## Format

Each session folder contains:

- `slides.md`: Marp presentation (dark theme, ready to present)
- `slides.html`: Rendered standalone HTML (open in any browser)
- `deployment.md`: Step-by-step live demo reference

---

## Render Slides

```bash
npm install -g @marp-team/marp-cli
marp session-01/slides.md          # interactive preview
marp session-01/slides.md --html   # export to HTML
marp session-01/slides.md --pdf    # export to PDF
```

---

**Open Minds Club**

*Ce qui ne se partage pas se perd*
