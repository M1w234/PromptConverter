# Prompt Comparer

A browser-based tool for comparing and analyzing different versions of AI prompts side-by-side with visual diff highlighting and AI-powered semantic analysis.

## Features

- **Side-by-Side Editing**: Compare 2-5 prompts simultaneously
- **Visual Diff Highlighting**: See additions (green) and deletions (red) in real-time
- **AI-Powered Analysis**: Get Claude's intelligent analysis of semantic differences
- **Editable While Comparing**: Make changes while viewing differences
- **Character & Word Counts**: Track prompt length in real-time

## Tech Stack

- Frontend: HTML, CSS, JavaScript (no dependencies)
- Backend: Vercel Serverless Functions
- API: Anthropic Claude API

## Deployment to Vercel

### Prerequisites

- A [Vercel account](https://vercel.com/signup) (free)
- An [Anthropic API key](https://console.anthropic.com)
- Git installed on your machine

### Step 1: Clone or Download This Repository

```bash
git clone <your-repo-url>
cd prompt-comparer-vercel
```

### Step 2: Install Vercel CLI (Optional)

You can deploy via the Vercel dashboard or use the CLI:

```bash
npm install -g vercel
```

### Step 3: Deploy to Vercel

#### Option A: Via Vercel Dashboard (Easiest)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your Git repository
3. Vercel will auto-detect the configuration
4. Add environment variable:
   - Key: `ANTHROPIC_API_KEY`
   - Value: Your API key (starts with `sk-ant-`)
5. Click "Deploy"

#### Option B: Via Vercel CLI

```bash
# Login to Vercel
vercel login

# Deploy
vercel

# Follow the prompts and add your ANTHROPIC_API_KEY when asked
```

### Step 4: Add Environment Variable

If you didn't add it during deployment:

1. Go to your project in Vercel dashboard
2. Settings → Environment Variables
3. Add:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: Your Anthropic API key
4. Redeploy if necessary

### Step 5: Access Your App

Vercel will give you a URL like: `https://your-app.vercel.app`

## Local Development

If you want to test locally before deploying:

### Option 1: Using Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Create .env file
cp .env.example .env
# Edit .env and add your API key

# Run locally
vercel dev
```

Your app will be available at `http://localhost:3000`

### Option 2: Using Node.js

You can also create a simple Express server for local testing:

```bash
# Install dependencies
npm init -y
npm install express dotenv

# Create server.js (see below)
node server.js
```

**server.js** (optional for local testing):
```javascript
require('dotenv').config();
const express = require('express');
const app = express();

app.use(express.json());
app.use(express.static('.'));

// Import and use the analyze function
const analyze = require('./api/analyze');
app.post('/api/analyze', analyze);

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

## Usage

1. Open the deployed URL
2. Paste two prompts into the text areas
3. Click "Show Differences" to see visual highlighting
4. Click "✨ Analyze with AI" to get Claude's analysis
5. Edit prompts while comparing
6. Copy or clear as needed

## Project Structure

```
prompt-comparer-vercel/
├── api/
│   └── analyze.js          # Vercel serverless function
├── index.html              # Frontend application
├── vercel.json             # Vercel configuration
├── .env.example            # Environment variable template
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `ANTHROPIC_API_KEY` | Your Anthropic API key | Yes |

## Security

- API key is stored securely on Vercel's servers (not in code)
- Never exposed to the browser
- CORS configured for your domain only

## Cost

- **Vercel**: Free tier supports this project
- **Anthropic API**: Pay per use (~$0.003 per analysis)

## Troubleshooting

### "API key not configured" error
- Make sure you added `ANTHROPIC_API_KEY` in Vercel environment variables
- Redeploy after adding the variable

### CORS errors
- Should not happen with this setup since we're using serverless functions
- If you see CORS errors, check that you're accessing via the Vercel domain

### Analysis not working
- Check Vercel function logs in the dashboard
- Verify your API key is valid at console.anthropic.com

## License

MIT

## Contributing

Feel free to submit issues and pull requests!
