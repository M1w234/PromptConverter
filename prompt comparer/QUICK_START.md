# Quick Start: Deploy to Vercel in 5 Minutes

## What You Need
- GitHub account
- Vercel account (free - sign up at vercel.com)
- Anthropic API key (from console.anthropic.com)

## Steps

### 1. Push to GitHub
```bash
# If not already a git repo
git init
git add .
git commit -m "Initial commit"

# Create a new repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/prompt-comparer.git
git push -u origin main
```

### 2. Deploy to Vercel

**Option A: Import from GitHub (Recommended)**
1. Go to https://vercel.com/new
2. Click "Import Git Repository"
3. Select your prompt-comparer repo
4. Vercel auto-detects settings - no configuration needed!
5. Click "Deploy"

**Option B: Use Vercel CLI**
```bash
npm install -g vercel
vercel login
vercel
```

### 3. Add API Key
1. Go to your project in Vercel dashboard
2. Settings → Environment Variables
3. Add new variable:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: `sk-ant-your-key-here`
   - **Environment**: Production (and Preview if you want)
4. Click "Save"

### 4. Redeploy (if necessary)
- If you added the API key after first deployment
- Go to Deployments tab
- Click "..." on latest deployment
- Click "Redeploy"

### 5. Done! 🎉
- Your URL: `https://your-project.vercel.app`
- Share it, use it, enjoy it!

## Testing Locally First

```bash
# Install Vercel CLI
npm install -g vercel

# Create .env file with your API key
echo "ANTHROPIC_API_KEY=sk-ant-your-key-here" > .env

# Run locally
vercel dev

# Open http://localhost:3000
```

## Common Issues

**"API key not configured"**
→ Add ANTHROPIC_API_KEY in Vercel environment variables and redeploy

**Changes not showing up**
→ Clear browser cache or open in incognito mode

**Function timeout**
→ Normal for first request (cold start), should be fast after

## Free Tier Limits
- Vercel: Unlimited hobby projects
- API costs: ~$0.003 per analysis (very cheap for personal use)

## Next Steps
- Customize the prompt analysis template in `api/analyze.js`
- Add more comparison features
- Share with your team!
