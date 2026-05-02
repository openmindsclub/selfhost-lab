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
  code {
    font-family: 'Cascadia Code', 'Fira Code', monospace;
    background: #1a1a1a;
    color: #e0e0e0;
    padding: 0.15rem 0.4rem;
    border-radius: 3px;
    font-size: 1.2rem;
  }
  pre {
    text-align: left;
    background: #1a1a1a;
    padding: 1rem 1.5rem;
    border-radius: 6px;
    font-size: 1.1rem;
    line-height: 1.7rem;
    width: 80%;
  }
---

# The SelfHost Lab
## Session 2: Own Your Workspace

---

## What We Covered Last Time

- Self-hosting = running your own server
- Nextcloud deployed in minutes with Coolify
- Your own Google Drive, under your control
- Same VPS. Same setup. Used again today.

---

## Who here uses Notion?

---

## The Problem with Notion

- Free tier is a trial, not a product
- Block limits. Guest limits. Version history limits.
- Paid tier requires international payment
- Your data lives on their servers, not yours
- Pricing changes. Features get paywalled. You have no say.
- AI slop everywhere. App gets slower every update.

---

## Vendor lock-in is the real cost

- Every hour in Notion builds on **their** format
- Templates, databases, linked pages: all trapped
- Export is incomplete by design
- The harder it is to leave, the more they profit

---

## AFFiNE

### Notion + Miro. On your server.

- Docs, databases, kanban boards
- Infinite whiteboard canvas
- Real-time collaboration
- Desktop app with offline mode
- MIT licensed, actually free

---

## Works offline too

- Desktop app stores everything locally
- No internet? Keep working. It syncs later.
- Your data is on your machine AND your server

---

## Let's see it

Docs. Slash commands. Databases. Kanban. Canvas.

---

## The stack

```
   AFFiNE Server
        │
   ┌────┴────┐
 Postgres   Redis
 (database) (cache + sync)

     All managed by Coolify.
     One-click deploy.
```

---

## Let's deploy it

Live. From scratch. Right now.

`affine.openmindsclub.net`

---

## This is the OMC workspace

- Running on the club's VPS
- Data stays on our server
- Open registration: sign up tonight
- Use it for notes, projects, planning, anything.

---

## Compare

| | Notion | AFFiNE Self-Hosted |
|---|---|---|
| Price | Free trial → paid | Free |
| Data ownership | Their servers | **Your server** |
| Offline | No | **Yes** |
| Whiteboard | No | **Yes** |
| Open source | No | **Yes** (MIT) |
| Payment barriers | Cards, intl. only | None |

---

## What about my existing Notion data?

- Export from Notion as Markdown + CSV
- Import into AFFiNE
- Database views can be recreated
- Not perfect, but structure survives

---

## Session 3

### We'll cross that bridge when we deploy it

*Suggestions welcome in #selfhost-lab*

---

## Resources

`affine.pro`
`github.com/toeverything/AFFiNE`
`affine.openmindsclub.net`

---

**Open Minds Club**

*Ce qui ne se partage pas se perd*
