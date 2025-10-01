# V-Compass Campus Chatbot

A standalone campus-specific chatbot using TF-IDF tokenization with Gemini AI integration.

## 🚀 Quick Deploy to Vercel

1. **Create new Git repository** with this folder's contents
2. **Import to Vercel** from [vercel.com](https://vercel.com)
3. **Add environment variable**: `GEMINI_API_KEY` = `AIzaSyD9HcVN-ujc6RPk6cglweXo0HryLSZ8pBQ`
4. **Deploy!**

See `STANDALONE_DEPLOY.md` for detailed instructions.

## 🧪 Local Development

```bash
npm install
npm start
```

Access at `http://localhost:3001`

## 📡 API Endpoints
- `GET /api/health` - Health check
- `POST /api/chat` - Chat with the bot  
- `GET /embed.html` - Widget embed page

## 🔧 Features
- TF-IDF similarity matching with unigrams + bigrams
- Campus knowledge base (professors, offices, departments)
- Gemini AI integration for enhanced responses
- Web widget ready for embedding
- CORS enabled for cross-origin requests
- Polite fallback responses

## 📊 Data Format
The chatbot uses `data/campus_data.json` with this structure:

```json
{
  "professors": [
    { "name": "Dr. A. Sharma", "department": "Computer Science", "cabinNumber": "CS-210", "email": "a.sharma@university.edu" }
  ],
  "offices": [
    { "name": "Admissions Office", "location": "Main Building", "room": "G-05", "email": "admissions@university.edu" }
  ],
  "departments": [
    { "name": "Placement Cell", "email": "placements@university.edu", "phone": "+91-98765-43210" }
  ]
}
```

## 🌐 Embed Widget
Add to any website:

```html
<script>
  window.VCOMPASS_ORIGIN = 'https://your-chatbot.vercel.app';
</script>
<script src="https://your-chatbot.vercel.app/widget.js" defer></script>
```

## 🔄 Reload Data
Edit `data/campus_data.json` and POST to `/api/reload` to refresh without restart.

## ⚙️ Environment Variables
- `GEMINI_API_KEY` - Google Gemini API key (required)
- `PORT` - Server port (auto-set by Vercel)