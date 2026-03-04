# Influencer Brief Generator
### Agency Creator Toolkit — App 4 of 5

Generates a complete creator brief and contract-ready deliverable checklist for TikTok, Instagram, YouTube, and Twitch campaigns. Built from the agency POV — pitching a creator to a brand with a professional brief that creators actually appreciate receiving.

**Powered by:** Claude (Anthropic) · Deployed on Vercel

---

## Deploy in 5 Steps

### 1. Create a Vercel account
[vercel.com](https://vercel.com) — free tier, no credit card needed.

### 2. Push to GitHub
```bash
cd influencer-brief
git init && git add . && git commit -m "Initial commit"
gh repo create influencer-brief --public --push
```

### 3. Import to Vercel
[vercel.com/new](https://vercel.com/new) → Import repo → Deploy

### 4. Add API key
Settings → Environment Variables → `ANTHROPIC_API_KEY` → your key

### 5. Redeploy
Deployments → latest → Redeploy → live at `https://influencer-brief.vercel.app`

---

## Project Structure
```
influencer-brief/
├── api/generate.js
├── public/index.html
├── vercel.json
└── README.md
```
