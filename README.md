# Varsha New Year 2026

A beautiful, interactive New Year 2026 wishing website with AI-powered personalized messages.

## Features

- 🎨 Beautiful animated envelope opening experience
- ⏰ Real-time relationship timer
- ✨ Interactive starfield animations
- 🔐 Biometric soulmate scanner
- 🤖 AI-powered personalized messages (Gemini API)
- 🚀 Warp speed animation
- 📱 Fully responsive design

## Deployment to Vercel

### Step 1: Initialize Git Repository

```bash
cd varsha-new-year-2026
git init
git add .
git commit -m "Initial commit"
```

### Step 2: Push to GitHub

1. Create a new repository on GitHub
2. Push your code:
```bash
git remote add origin <your-github-repo-url>
git branch -M main
git push -u origin main
```

### Step 3: Import to Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New Project"
3. Import your GitHub repository
4. Vercel will auto-detect the settings

### Step 4: Set Environment Variable

1. In your Vercel project, go to **Settings** → **Environment Variables**
2. Add:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** Your Google Gemini API key
   - **Environment:** All (Production, Preview, Development)
3. Click **Save**

### Step 5: Deploy

Vercel will automatically deploy. After deployment:
1. Go to **Deployments** tab
2. If needed, click **Redeploy** to ensure environment variables are loaded

## Getting Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the key and add it to Vercel

## Project Structure

```
varsha-new-year-2026/
├── index.html          # Main HTML file
├── api/
│   └── generate.js     # Vercel serverless function for Gemini API
├── vercel.json         # Vercel configuration
├── package.json        # Project dependencies
└── ENV_SETUP.md        # Detailed environment setup guide
```

## Local Development

```bash
npm install
npx vercel dev
```

## Notes

- The website includes fallback messages if the API is unavailable
- All API calls are server-side only (secure)
- The project is ready for production deployment

