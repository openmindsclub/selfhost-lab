# Session 02: AFFiNE Deployment Reference
## Deploy AFFiNE on Coolify

---

## Prerequisites

- Coolify is running on your VPS
- Your VPS has at least **2GB RAM** (AFFiNE + Postgres + Redis)

---

## Step 1: Create a Project

1. Open your Coolify dashboard
2. Click **New Project**
3. Name it whatever you like
4. Inside the project, add a new **Environment** (e.g. `production`)

---

## Step 2: Deploy AFFiNE (One Click)

1. Inside your environment, click **New Resource**
2. Choose **Service**
3. Go to the **One-Click Services** tab
4. Search for **AFFiNE**
5. Select it and click **Deploy**

That's it. No config needed. Coolify provisions everything automatically:
- The AFFiNE server container
- A Postgres database
- A Redis cache
- All internal networking between them

Coolify assigns a default URL (something like `http://your-vps-ip:3010`). Use that to access your instance.

---

## Step 3: Wait for Deploy

Click **Deploy** and watch the logs. The startup sequence takes **2 to 3 minutes**:

1. Pulls the AFFiNE Docker image (largest step, around 500MB)
2. Starts Postgres and runs database migrations
3. Starts Redis
4. Starts the AFFiNE server

When all containers show **Running** / **Healthy**, the service is ready.

---

## Step 4: First Login and Admin Setup

1. Open the Coolify-assigned URL in your browser
2. Click **Sign Up**
3. Create your account: **the first account registered becomes the admin**
4. You land in your personal workspace

### Access the Admin Panel

Go to your AFFiNE URL followed by `/admin`.

From the admin panel you can:
- See all registered users
- Enable or disable open registration
- Manually add users without requiring email verification
- Set storage limits per user

Enable **open registration** if you want people to sign up on their own without you adding them manually.

---

## Step 5: Create a Workspace

1. In AFFiNE, click **Create Workspace** (top left)
2. Name it whatever you like
3. Go to **Settings > Members** and enable invites via link
4. Copy the invite link and share it with your team

---

## Step 6: Connect the Desktop App

1. Download AFFiNE desktop from [affine.pro/download](https://affine.pro/download)
2. Open the app
3. On the sign-in screen, click **Self-hosted**
4. Enter the URL of your instance
5. Sign in with your account
6. The workspace syncs to your local machine

The desktop app stores a local copy. Disable WiFi briefly to see that it still works offline, then reconnect and watch it sync.

---

## Troubleshooting

### Site shows "502 Bad Gateway"
- AFFiNE is still starting up. Wait 30 seconds and refresh.
- Check Coolify logs for errors.

### AFFiNE starts but shows database errors
- Go to Coolify, find the Postgres container, check its logs.
- Sometimes Postgres takes longer than AFFiNE expects on first deploy. Restart the AFFiNE container from Coolify.

### Out of memory / containers crash on 1GB VPS
- AFFiNE + Postgres + Redis needs at least 2GB RAM.
- On a 1GB VPS, swap can help but performance will be poor. Upgrade to 2GB RAM.

---

## Next Steps

### Adding a Custom Domain (optional)

In Coolify, go to your AFFiNE service > **Domains** and add your custom domain. Set the `AFFINE_SERVER_EXTERNAL_URL` environment variable to match.

> **Note:** DNS propagation takes time. Coolify's auto-generated URL works fine until your domain is ready.

### Setting Up Email (optional)

By default, email features (password resets, invitation emails) do not work until you provide SMTP credentials. Without email, you can still manually add users from the admin panel.

To enable email, add these environment variables in Coolify and redeploy:

```
MAILER_HOST=smtp.resend.com
MAILER_PORT=465
MAILER_USER=resend
MAILER_PASSWORD=<your-api-key>
MAILER_SENDER=My Workspace <noreply@example.com>
```

Then configure the email server in AFFiNE Admin > **Settings > Notification**.

### Backups

Coolify can run scheduled backups of your Postgres database to S3-compatible storage. In Coolify: go to the Postgres service > **Backups** > configure destination and schedule.
