---
marp: true
theme: default
style: |
  section {
    font-family: 'Segoe UI', system-ui, sans-serif;
    background: #0f0f0f;
    color: #f0f0f0;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  h1 {
    font-size: 2.4rem;
    color: #ffffff;
  }
  h2 {
    font-size: 2.8rem;
    color: #ffffff;
    font-weight: 700;
  }
  ul {
    text-align: left;
    font-size: 1.6rem;
    line-height: 2.2rem;
  }
  table {
    font-size: 1.4rem;
    margin-top: 1rem;
  }
  th {
    background: #1e1e1e;
    color: #aaaaaa;
  }
  td {
    background: #181818;
  }
  em {
    color: #666666;
    font-style: normal;
    font-size: 1rem;
  }
---

# The SelfHost Lab
## Session 1: Nextcloud

---

## Who here uses Google Drive or iCloud?

---

## Do you actually own that data?

---

## Free is not free

These services are not actually free. You pay with your data. Your files
are scanned, your usage is profiled, your behavior is sold to advertisers.
A self-hosted tool runs on your own server. Nobody else sees it.

---

## Platform dependency is a trap

Google has killed over 250 products. If they kill one you depend on, you
lose everything. Your account can be locked with no warning and no human
support. Free tiers shrink, storage limits drop, features get paywalled.
All without asking you.

---

## Your money funds this

Google's Project Nimbus provides cloud and AI services to the Israeli
military. Amazon Web Services hosts infrastructure used in surveillance and
military operations. Every subscription and every gigabyte you store is
revenue that funds those contracts. Self-hosting is a direct, measurable
way to stop feeding that pipeline. Not symbolic. Practical.

---

## It costs almost nothing

A VPS starts at $3-5/month. Less than Google One, iCloud+, or Notion Pro.
No international payment? Self-hosting sidesteps that entirely.

---

## What is a VPS?

A Virtual Private Server is a remote computer with Linux installed, running 24/7
in a datacenter. You rent it, you control it, nobody else has access to it.

---

## What is Coolify?

A tool you install on your VPS in one command. 
It gives you a dashboard to deploy apps by filling a form and clicking Deploy. 
No config files. No manual setup.

---

## What is Nextcloud?

- Your own Google Drive
- Runs on your server
- File upload and sync
- Public share links
- Mobile app (iOS and Android)

---

## Let's build it

Live. From scratch. Right now.

---

## Series

| # | Tool | Replaces |
|---|---|---|
| 1 | **Nextcloud** | Google Drive |
| 2 | Immich | Google Photos |
| 3 | Vaultwarden | 1Password |
| 4 | AppFlowy | Notion |
| 5 | Coolify | Vercel / Netlify |

---

**Open Minds Club**

*Ce qui ne se partage pas se perd*
