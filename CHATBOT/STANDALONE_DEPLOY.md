# Standalone Chatbot Deployment

## Quick Vercel Deployment

### 1. Create New Git Repository
- Create a new repository on GitHub/GitLab
- Copy only the `chatbot/CHATBOT` folder contents to the new repo

### 2. Deploy on Vercel
- Go to [vercel.com](https://vercel.com)
- Import your chatbot repository
- **Framework Preset**: Other
- **Build Command**: Leave empty
- **Output Directory**: Leave empty

### 3. Set Environment Variable
- **Name**: `GEMINI_API_KEY`
- **Value**: `AIzaSyD9HcVN-ujc6RPk6cglweXo0HryLSZ8pBQ`

### 4. Deploy
Click "Deploy" - your chatbot will be live!

## Test Your Deployment
- Visit: `https://your-chatbot.vercel.app/health`
- Test widget: `https://your-chatbot.vercel.app/embed.html`

## Files Included
✅ `server.js` - Main server
✅ `package.json` - Dependencies  
✅ `vercel.json` - Deployment config
✅ `.env` - Environment variables
✅ `public/` - Static files (widget, CSS)
✅ `data/` - Knowledge base

## Next Steps
After deployment, use your chatbot URL in the main V-Compass app by updating the `REACT_APP_CHATBOT_URL` environment variable.