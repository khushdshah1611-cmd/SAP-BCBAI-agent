# BCBAI Exam Assistant

An AI-powered exam prep tool for the **SAP Certified Associate – Business AI (BCBAI)** certification, pre-loaded with the official 108-page learning journey content.

## 🚀 Deploy to Vercel (3 steps)

### Step 1 — Push to GitHub
1. Create a new repository at [github.com/new](https://github.com/new)
2. Run these commands in the project folder:
```bash
git init
git add .
git commit -m "BCBAI Exam Assistant"
git remote add origin https://github.com/YOUR_USERNAME/bcbai-agent.git
git push -u origin main
```

### Step 2 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → Sign up free with GitHub
2. Click **"Add New Project"** → Import your `bcbai-agent` repo
3. Framework: **Vite** (auto-detected) — click **Deploy**
4. Done! You'll get a URL like `bcbai-agent.vercel.app` ✅

### Step 3 — Share the URL
- Send the Vercel URL to anyone who needs it
- Each user enters their own Anthropic API key once (stored in their browser only)
- Get API keys free at [console.anthropic.com](https://console.anthropic.com)

## 🔧 Run Locally
```bash
npm install
npm run dev
```
Open http://localhost:5173

## 📋 Features
- **108-page BCBAI content pre-loaded** — AI answers from your material first
- **Exam Mode** — ultra-concise answers for recall during the exam
- **8 quick-start questions** covering all major topic areas
- **Structured answers**: Core Answer → Key Points → Example → Exam Tip
- **API key stored locally** — never sent to any server except Anthropic
