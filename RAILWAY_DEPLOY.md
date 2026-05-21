# Hussar Stables — Railway Deployment Guide

## Overview

This guide walks you through deploying the Hussar Stables full-stack app on [Railway](https://railway.app). The app requires a **Node.js service** and a **MySQL database**.

---

## Step 1 — Push code to GitHub

Railway deploys from a Git repository.

1. Export the project code (click **⋯ → Download as ZIP** in the Manus Management UI)
2. Unzip it and copy the three files from this folder (`Dockerfile`, `railway.toml`, `.env.example`) into the root of the project
3. Create a new GitHub repository and push the code:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/hussar-stables.git
git push -u origin main
```

---

## Step 2 — Create a Railway project

1. Go to [railway.app](https://railway.app) and sign in
2. Click **New Project → Deploy from GitHub repo**
3. Select your `hussar-stables` repository
4. Railway will detect the `Dockerfile` automatically

---

## Step 3 — Add a MySQL database

1. In your Railway project, click **+ New → Database → MySQL**
2. Once provisioned, click the MySQL service and copy the **`DATABASE_URL`** from the **Connect** tab
3. You will paste this into your environment variables in Step 4

---

## Step 4 — Set environment variables

In Railway, go to your app service → **Variables** tab and add all variables from `.env.example`. The critical ones are:

| Variable | Where to get it |
|---|---|
| `DATABASE_URL` | Railway MySQL plugin → Connect tab |
| `JWT_SECRET` | Run `openssl rand -hex 32` in your terminal |
| `STRIPE_SECRET_KEY` | Stripe Dashboard → Developers → API Keys |
| `STRIPE_WEBHOOK_SECRET` | See Step 6 below |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe Dashboard → Developers → API Keys |
| `REDDIT_CAPI_ACCESS_TOKEN` | Already have this (the JWT token you provided) |
| `BUILT_IN_FORGE_API_KEY` | Your OpenAI API key (for blog auto-generation) |

> **Note on Storage:** The site uses S3-compatible storage for uploaded images. You need to either set up an AWS S3 bucket or a Cloudflare R2 bucket and fill in the `AWS_*` variables. Cloudflare R2 has a generous free tier and works well with Railway.

---

## Step 5 — Run database migrations

After the first deploy, open a Railway shell (your service → **Shell** tab) and run:

```bash
pnpm db:push
```

This creates all the database tables.

---

## Step 6 — Set up Stripe webhook

1. Go to [Stripe Dashboard → Developers → Webhooks](https://dashboard.stripe.com/webhooks)
2. Click **Add endpoint**
3. Set the URL to: `https://YOUR_RAILWAY_DOMAIN/api/stripe/webhook`
4. Select events: `checkout.session.completed`, `payment_intent.succeeded`
5. Copy the **Signing secret** and set it as `STRIPE_WEBHOOK_SECRET` in Railway

---

## Step 7 — Connect your custom domain

1. In Railway, go to your service → **Settings → Networking → Custom Domain**
2. Add `hussarstables.com` and `www.hussarstables.com`
3. Railway will show you DNS records — add them in your DNS provider (Cloudflare, Namecheap, etc.)

---

## Step 8 — Verify deployment

Once deployed, visit your Railway URL and check:

- [ ] Home page loads
- [ ] Blog articles load
- [ ] Summer Camp page loads with Stripe checkout
- [ ] Intro Lesson booking page loads
- [ ] Login works (if keeping Manus OAuth)

---

## Important Notes

### Manus OAuth
The site currently uses Manus OAuth for user login. If you want to keep this working on Railway, you need to update the **allowed redirect URLs** in your Manus OAuth app settings to include your Railway domain.

### Built-in LLM (blog auto-generation)
The `BUILT_IN_FORGE_API_URL` and `BUILT_IN_FORGE_API_KEY` were Manus-specific. On Railway, set these to your OpenAI API key and `https://api.openai.com/v1` to keep the blog auto-generation working.

### Scheduled tasks (daily blog publishing)
The daily auto-publishing cron job was managed by Manus. On Railway, you can add a **Cron Job** service pointing to your app's heartbeat endpoint, or use Railway's built-in cron syntax in `railway.toml`.

---

## Estimated Monthly Cost on Railway

| Resource | Estimated cost |
|---|---|
| Node.js service (Hobby plan) | $5/month |
| MySQL database | $5/month |
| **Total** | **~$10/month** |
