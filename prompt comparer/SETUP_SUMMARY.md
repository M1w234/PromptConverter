# Prompt Comparer - Vercel Setup Summary

## What Changed from Standalone Version

### Before (Standalone HTML)
- ❌ CORS errors with Anthropic API
- ❌ API key visible in browser
- ✅ Double-click to open
- ❌ Required users to manage their own API keys

### After (Vercel Deployment)
- ✅ No CORS issues
- ✅ API key secure on server
- ✅ Works on any device with the URL
- ✅ Professional deployment
- ❌ Requires deployment step (one-time, 5 minutes)

## File Structure

```
prompt-comparer-vercel/
├── api/
│   └── analyze.js          # Backend API endpoint (serverless function)
├── index.html              # Frontend (modified to call backend)
├── vercel.json             # Deployment config
├── package.json            # Project metadata
├── .env.example            # Template for environment variables
├── .gitignore              # Don't commit .env file!
├── README.md               # Full documentation
└── QUICK_START.md          # 5-minute deployment guide
```

## Key Changes Made

### 1. Created Backend API (`api/analyze.js`)
- Serverless function that runs on Vercel
- Receives prompts from frontend
- Calls Anthropic API with YOUR key (stored securely)
- Returns analysis to frontend
- Handles CORS automatically

### 2. Modified Frontend (`index.html`)
- Removed API key input fields
- Changed `analyzeWithAI()` to call `/api/analyze` instead of Anthropic directly
- Everything else works exactly the same
- Visual diff, editing, copy/paste all unchanged

### 3. Added Configuration Files
- `vercel.json`: Tells Vercel how to deploy
- `.env.example`: Shows what environment variables are needed
- `.gitignore`: Prevents committing sensitive files
- `package.json`: Standard Node.js project file

## Deployment Options

### Option 1: Vercel Dashboard (Easiest) ⭐
1. Push to GitHub
2. Import to Vercel
3. Add API key as environment variable
4. Deploy
5. Done!

### Option 2: Vercel CLI
```bash
npm install -g vercel
vercel login
vercel
```

### Option 3: Other Platforms
The same code works on:
- Netlify (with Functions)
- Railway
- Render
- Any platform supporting Node.js

## After Deployment

You'll get a URL like:
```
https://prompt-comparer-abc123.vercel.app
```

- Share this URL with anyone
- Works on any device
- No setup needed for users
- API calls go through your backend
- You pay for API usage (very cheap)

## Cost Breakdown

### Vercel Hosting
- **Free tier**: Unlimited hobby projects
- **Bandwidth**: 100GB/month free
- **Functions**: 100GB-hours/month free
- This project uses: ~1% of free limits

### Anthropic API
- **Claude Sonnet 4**: ~$3 per million input tokens
- Each analysis: ~500 tokens = $0.0015
- **100 analyses = $0.15**
- Very affordable for personal use

## Security Notes

### ✅ Good
- API key stored on Vercel (encrypted)
- Never exposed to browser
- Only your backend can use it
- GitHub repo has no secrets

### ⚠️ Important
- Don't commit `.env` file (already in .gitignore)
- Don't share your Vercel API key environment variable
- Rotate API key if compromised

## Comparison: Standalone vs Vercel

| Feature | Standalone | Vercel |
|---------|-----------|---------|
| Setup Time | 0 minutes | 5 minutes |
| CORS Issues | Yes | No |
| API Key Security | Exposed | Hidden |
| Sharing | Send HTML file | Send URL |
| Updates | Re-send file | Auto-updates |
| Works Offline | Yes (except AI) | No |
| Multi-device | No | Yes |
| Professional | No | Yes |

## Next Steps

1. **Deploy Now**: Follow QUICK_START.md
2. **Test Locally**: Run `vercel dev` to test before deploying
3. **Customize**: Modify the analysis prompt in `api/analyze.js`
4. **Share**: Give the URL to anyone who needs it

## Troubleshooting

**"Failed to load resource: net::ERR_FAILED"**
→ Check that API key is set in Vercel environment variables

**Analysis takes 10+ seconds first time**
→ Normal! Cold start for serverless functions. Subsequent requests are fast.

**"API key not configured on server"**
→ Go to Vercel project settings → Add ANTHROPIC_API_KEY environment variable

**Need help?**
→ Check the full README.md or Vercel documentation

## Summary

You now have a **professional, deployable version** of the Prompt Comparer that:
- Works with Claude API (no CORS)
- Keeps your API key secure
- Can be shared via URL
- Costs almost nothing to run
- Takes 5 minutes to deploy

Ready to deploy? Start with `QUICK_START.md`! 🚀
