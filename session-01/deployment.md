# Session 01: Nextcloud Deployment Reference
## Deploy Nextcloud on Coolify

---

## Prerequisites

- A VPS with a fresh Linux install (Ubuntu or Debian recommended)
- SSH access to the VPS

---

## Step 1: Connect to Your VPS

```bash
ssh root@YOUR_VPS_IP
```

---

## Step 2: Update the System

```bash
apt update && apt -y upgrade
```

Always update before installing anything. This pulls the latest packages and security patches.

---

## Step 3: Install Coolify

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

One command. Coolify installs itself: Docker, a reverse proxy, and its own web dashboard. Wait for the install to finish.

---

## Step 4: Open Coolify

1. Open `http://YOUR_VPS_IP:8000` in your browser
2. Create an admin account
3. Log in

From here on, everything is point and click. No terminal needed.

---

## Step 5: Create a Project

1. Click **New Project**
2. Name it whatever you like
3. Add a new **Environment** (e.g. `production`)

---

## Step 6: Deploy Nextcloud

1. Inside your environment, click **New Resource**
2. Choose **Service**
3. Go to the **One-Click Services** tab
4. Search for **Nextcloud Postgres** and select it

Fill in the form:

| Field | Value |
|---|---|
| Service name | `nextcloud` |
| Timezone | Your timezone (e.g. `Africa/Algiers`) |
| Admin user | `admin` |
| Admin password | (choose a strong password) |
| DB name | `nextcloud` |
| DB user | `nextcloud` |
| DB password | (choose a strong password) |
| Redis password | (choose a strong password) |

Leave the domain field blank. Coolify assigns a default URL automatically.

Click **Deploy**.

Coolify pulls the images and starts Nextcloud, a Postgres database, and a Redis cache. Wait until all containers show **Running** / **Healthy**.

---

## Step 7: First Login

1. Copy the Coolify-assigned service URL
2. Open it in your browser
3. Log in with the admin credentials you set

---

## Troubleshooting

### Containers stuck on "Starting"
- Wait a minute or two. Nextcloud needs time to initialize the database.
- Check container logs in Coolify for errors.

### Can't log in
- Double-check the admin credentials you set in the form.
- In Coolify, go to the Nextcloud service > **Environment Variables** to verify the values.

---

## VPS Options

| Provider | Price | Payment |
|---|---|---|
| Contabo | ~$4/mo | PayPal, card |
| Hetzner | ~$4/mo | Card |
| OVHcloud | ~$4/mo | Card |
| Local DZ resellers | Varies | CCP, BaridiMob, CIB |
