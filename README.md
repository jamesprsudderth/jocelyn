# Advocacy & Action Packet — Joselynn Vidot

**Confidential** — Residential Treatment Toxicology Result Advocacy Plan

## What This Is

A self-contained static website containing a complete advocacy and action packet for navigating a contested toxicology result in residential treatment. Includes situation assessment, action plans, speaking scripts, letter templates, checklists, and a documentation log.

## Files

```
index.html    ← Entire site (self-contained: HTML + CSS + JS)
vercel.json   ← Vercel deployment config
README.md     ← This file
```

## Deploy to Vercel

### Option A — Vercel CLI (fastest)

1. Install the Vercel CLI if you haven't:
   ```bash
   npm i -g vercel
   ```

2. Navigate to this folder in your terminal:
   ```bash
   cd path/to/this/folder
   ```

3. Deploy:
   ```bash
   vercel
   ```

4. Follow the prompts. When asked about settings, accept the defaults.

5. Vercel will give you a live URL. Done.

### Option B — Vercel Dashboard (no terminal needed)

1. Go to [vercel.com](https://vercel.com) and sign in (or create an account).
2. Click **"Add New…" → "Project"**.
3. Choose **"Import Git Repository"** and push this folder to a GitHub/GitLab/Bitbucket repo first, OR:
4. Use the **Vercel CLI** drag-and-drop method: just run `vercel` in the folder.

### Option C — Direct file upload via GitHub

1. Create a new repository on GitHub.
2. Upload `index.html` and `vercel.json` to the root.
3. Go to Vercel → New Project → Import that repo.
4. Deploy with default settings.

## Local Preview

Open `index.html` directly in any browser. No server needed.

## Print

The site includes print-friendly styling. Use your browser's print function (Ctrl+P / Cmd+P) to generate a clean PDF version.

## Privacy

- The site includes `noindex, nofollow` meta tags and HTTP headers to prevent search engine indexing.
- No analytics, tracking, or external API calls are made.
- All content is static and client-side only.
- For additional privacy, use a Vercel deployment with password protection or restrict the URL.

## Disclaimer

This document is advocacy support material. It does not constitute legal advice. All communications should be reviewed with an attorney if legal proceedings are involved.
