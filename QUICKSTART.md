# Quick Start Guide

## 🚀 Get Running in 5 Minutes

### Option 1: Frontend Only (With Mock Data)

For testing the UI without the Python backend:

```bash
# Install dependencies
pnpm install

# Start the dev server
pnpm dev

# Open http://localhost:3000
```

The UI will work with mock data when the backend is unavailable.

---

### Option 2: Full Stack (With Python Backend)

#### Step 1: Set Up Python Backend

```bash
# Navigate to python backend
cd python-backend

# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Download SpaCy model (required for aspect extraction)
python -m spacy download en_core_web_sm
```

#### Step 2: Start Python Backend

```bash
# While in python-backend/ with venv activated
python app.py

# You should see:
# [INIT] Models loaded successfully
# Running on http://127.0.0.1:3001
```

#### Step 3: Start Frontend (New Terminal)

```bash
# From project root
pnpm install
pnpm dev

# Opens http://localhost:3000
```

#### Step 4: Test It!

1. Go to http://localhost:3000
2. Paste in a review like: _"Great battery life but the screen is too dim and the keyboard feels cheap"_
3. Click "Analyze Review"
4. See aspects extracted with sentiment predictions!

---

## 📊 Understanding the Output

**Aspects** like `battery life`, `screen`, `keyboard` are extracted and tagged with:
- **Sentiment**: Positive ✅ / Negative ❌ / Neutral 😐
- **Confidence**: 0-100% probability

**Summary** shows:
- Count of positive, negative, and neutral aspects
- Total aspects found
- Average confidence score

---

## 🔧 Configuration

### Python Backend Settings

Edit `python-backend/.env`:
```
PORT=3001                          # Backend server port
FLASK_ENV=development              # development or production
DEBUG=true                         # Enable debug mode
CORS_ORIGINS=http://localhost:3000 # Frontend origin
```

### Frontend Settings

Create `.env.local` in project root:
```
PYTHON_API_URL=http://localhost:3001
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000
```

---

## 🎓 Next Steps

### Train Custom Models

Fine-tune BERT and RoBERTa on your own data:

```bash
cd python-backend
python scripts/train_models.py
```

Models will be saved to `models/checkpoints/` and automatically loaded during inference.

### Explore the API

Test the Python backend directly:

```bash
# Health check
curl http://localhost:3001/api/python/health

# Analyze a review
curl -X POST http://localhost:3001/api/python/analyze \
  -H "Content-Type: application/json" \
  -d '{"review": "Great product but too expensive"}'

# Batch analysis
curl -X POST http://localhost:3001/api/python/batch \
  -H "Content-Type: application/json" \
  -d '{"reviews": ["review 1", "review 2"]}'
```

### Deploy to Vercel

```bash
# 1. Push to GitHub
git add .
git commit -m "Initial ABSA system"
git push

# 2. Go to vercel.com and click "Import Project"
# 3. Select your GitHub repo
# 4. Click Deploy

# That's it! Vercel will automatically:
# - Deploy your Next.js frontend
# - Deploy your Flask backend as a Python service
# - Connect them with the /api/python prefix
```

---

## 🐛 Troubleshooting

### "Failed to reach analysis service"
- Make sure Python backend is running: `python python-backend/app.py`
- Check backend is on port 3001
- See console logs for connection errors

### "Models not found"
- Download SpaCy model: `python -m spacy download en_core_web_sm`
- BERT/RoBERTa will auto-download from HuggingFace on first use
- Check internet connection

### "Port 3001 already in use"
- Find process: `lsof -i :3001` (macOS/Linux) or `netstat -ano | findstr :3001` (Windows)
- Kill it or use different port: `python python-backend/app.py --port 3002`

### Memory issues
- Models need ~4GB RAM to load
- Inference uses additional ~1GB per request
- Close other applications if getting OOM errors

---

## 📚 Architecture Overview

```
Browser (Next.js)
      ↓
/api/analyze (Next.js API Route)
      ↓
http://localhost:3001 (Flask Backend)
      ↓
Transformers + SpaCy (Python)
      ↓
Results JSON
      ↓
AspectCard Components
```

---

## ✨ Features to Explore

- **Example Reviews**: Click the pre-filled review examples in the input form
- **Analysis History**: Scroll down to see and re-run previous analyses
- **Confidence Scores**: Hover over aspect cards to see confidence breakdown
- **Responsive Design**: Works great on mobile, tablet, and desktop

---

## 📖 Full Documentation

See `README.md` for:
- Complete project structure
- API endpoint documentation
- Training pipeline details
- Deployment instructions
- Performance metrics
- Contributing guidelines

---

## 🎯 Common Use Cases

### Testing the UI
```bash
pnpm dev  # Frontend only, mock data
```

### Development
```bash
# Terminal 1
cd python-backend && python app.py

# Terminal 2
pnpm dev

# Terminal 3 (testing)
curl http://localhost:3000/api/analyze -X POST -d '{"review":"..."}'
```

### Production
```bash
# Just deploy to Vercel - everything is configured in vercel.json
git push origin main
```

---

Enjoy analyzing reviews! 🎉
