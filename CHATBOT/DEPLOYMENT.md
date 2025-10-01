# V-Compass Chatbot Deployment Guide

## Standalone Chatbot Deployment on Vercel

### Prerequisites
- Vercel account
- Git repository
- Gemini API key

### Step 1: Prepare for Deployment

1. **Environment Variables**: Create a `.env` file (for local testing):
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   PORT=3001
   ```

2. **Verify Files**: Ensure these files exist:
   - `server.js` (main server file)
   - `package.json` (dependencies)
   - `vercel.json` (deployment config)
   - `public/` directory (static files)
   - `data/` directory (knowledge base)

### Step 2: Deploy to Vercel

#### Option A: Vercel CLI
```bash
# Install Vercel CLI
npm i -g vercel

# Navigate to chatbot directory
cd chatbot/CHATBOT

# Deploy
vercel

# Set environment variables
vercel env add GEMINI_API_KEY
```

#### Option B: Vercel Dashboard
1. Go to [vercel.com](https://vercel.com)
2. Import your Git repository
3. Set root directory to `chatbot/CHATBOT`
4. Add environment variable: `GEMINI_API_KEY`
5. Deploy

### Step 3: Test Deployment
- Visit your deployed URL
- Test the `/health` endpoint
- Test the chatbot widget at `/embed.html`

### Step 4: Update Widget Configuration
After deployment, update your main app's chatbot widget to use the new URL:

```javascript
// In your React app
const CHATBOT_URL = 'https://your-chatbot-app.vercel.app';
```

## Combined Deployment (Main App + Chatbot)

### Option 1: Monorepo Structure
```
project/
├── chatbot/CHATBOT/          # Chatbot backend
├── src/                      # React frontend
├── package.json              # Main app dependencies
└── vercel.json               # Combined deployment config
```

### Option 2: Separate Deployments
1. Deploy chatbot standalone (as above)
2. Deploy main React app separately
3. Configure CORS and API endpoints

## Environment Variables Needed
- `GEMINI_API_KEY`: Your Google Gemini API key
- `PORT`: Automatically set by Vercel (optional locally)

## Troubleshooting
- Ensure all dependencies are in `package.json`
- Check Vercel function logs for errors
- Verify CORS settings for cross-origin requests
- Test API endpoints individually