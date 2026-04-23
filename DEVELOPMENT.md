# Development Guide

## Project Overview

This is a full-stack aspect-based sentiment analysis system with:
- **Frontend**: Next.js 16 + React 19 + TypeScript + Tailwind CSS
- **Backend**: Flask + PyTorch + Transformers + SpaCy
- **Models**: Fine-tuned BERT (aspect extraction) + RoBERTa (sentiment classification)
- **Deployment**: Vercel with experimentalServices for Python backend

## Development Environment Setup

### Prerequisites

- Node.js 18+ (for Next.js frontend)
- Python 3.11+ (for Flask backend)
- 8GB+ RAM (for model loading)
- Git (for version control)

### Initial Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd v0-project

# Install Node dependencies
pnpm install  # or npm install / yarn install

# Set up Python virtual environment
cd python-backend
python -m venv venv
source venv/bin/activate  # macOS/Linux: source venv/bin/activate, Windows: venv\Scripts\activate
pip install -r requirements.txt

# Download SpaCy model
python -m spacy download en_core_web_sm

cd ..
```

### Environment Configuration

Create `.env.local` in project root:
```env
PYTHON_API_URL=http://localhost:3001
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000
```

Create `python-backend/.env`:
```env
PORT=3001
FLASK_ENV=development
DEBUG=true
CORS_ORIGINS=http://localhost:3000,http://localhost:3001
```

---

## Running Locally

### Development Mode (All Services)

**Terminal 1 - Python Backend:**
```bash
cd python-backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
python app.py
# Output: Running on http://127.0.0.1:3001
```

**Terminal 2 - Next.js Frontend:**
```bash
pnpm dev
# Output: ▲ Next.js 16.0.0
#         ► Local:        http://localhost:3000
```

**Terminal 3 - Testing (optional):**
```bash
# Health check
curl http://localhost:3001/api/python/health

# Analyze a review
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"review": "Great product but expensive"}'
```

Visit http://localhost:3000 in your browser.

### Frontend-Only Mode (Without Backend)

```bash
pnpm dev
```

The UI will load with mock data. Good for UI development without the Python backend.

---

## Code Structure

### Frontend Architecture

```
app/
├── layout.tsx           # Root layout with metadata
├── page.tsx             # Main dashboard page
├── globals.css          # Global styles
└── api/
    └── analyze/
        └── route.ts     # API bridge to Python backend

components/
├── ReviewInput.tsx      # Review input form
├── AspectCard.tsx       # Individual aspect card
├── ResultsVisualization.tsx  # Results layout
└── AnalysisHistory.tsx  # Previous analyses

lib/
├── types.ts             # TypeScript interfaces
└── utils.ts             # Helper functions
```

### Backend Architecture

```
python-backend/
├── app.py               # Flask application entry point
├── requirements.txt     # Python dependencies
├── models/
│   ├── aspect_extractor.py     # Aspect extraction logic
│   ├── sentiment_classifier.py  # Sentiment classification logic
│   └── __init__.py
├── utils/
│   ├── preprocessing.py # Text preprocessing utilities
│   ├── constants.py     # Configuration and constants
│   └── __init__.py
└── scripts/
    ├── train_models.py  # Model training script
    └── __init__.py
```

---

## Development Workflow

### Adding a New Feature

#### Frontend
1. Create component in `components/`
2. Add types to `lib/types.ts`
3. Import and use in `app/page.tsx`
4. Test with `pnpm dev`

Example:
```typescript
// components/NewFeature.tsx
import { AspectResult } from '@/lib/types';

export default function NewFeature({ data }: { data: AspectResult[] }) {
  return <div>Feature content</div>;
}
```

#### Backend
1. Add model method in `python-backend/models/`
2. Add utility function in `python-backend/utils/`
3. Add Flask endpoint in `python-backend/app.py`
4. Test with curl:

```bash
curl -X POST http://localhost:3001/api/python/new-endpoint \
  -H "Content-Type: application/json" \
  -d '{"data": "..."}'
```

### Modifying Existing Components

**Review Input Component:**
- Edit `components/ReviewInput.tsx`
- Update example reviews if needed
- Adjust character limits in `app.py`

**Results Display:**
- Edit `components/AspectCard.tsx` for styling
- Edit `components/ResultsVisualization.tsx` for layout

**API Endpoints:**
- Edit `python-backend/app.py` for Flask routes
- Edit `app/api/analyze/route.ts` for Next.js bridge

---

## Testing

### Frontend Testing

```bash
# Run dev server
pnpm dev

# Test in browser
# 1. Open http://localhost:3000
# 2. Fill in review form
# 3. Check browser console for errors
# 4. Verify results display correctly
```

### Backend Testing

```bash
# With backend running, test endpoints
curl http://localhost:3001/api/python/health
curl -X POST http://localhost:3001/api/python/analyze \
  -H "Content-Type: application/json" \
  -d '{"review": "Test review text"}'
```

### Integration Testing

```bash
# Test full flow through Next.js API route
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"review": "Test review text"}'

# Should return same as direct backend call
```

---

## Debugging

### Frontend Debugging

**Browser DevTools:**
```javascript
// In browser console
console.log('[v0] Current state:', state)
console.log('[v0] API response:', response)
```

**Check Network Tab:**
- Monitor API requests to `/api/analyze`
- Check response status and payload
- Look for CORS errors

**VS Code Debugging:**
Add to `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js Debug",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/node_modules/.bin/next",
      "args": ["dev"],
      "console": "integratedTerminal"
    }
  ]
}
```

### Backend Debugging

**Check Flask Logs:**
```bash
# Terminal running Flask will show:
# [INFO] Loading models...
# [ERROR] Failed to load...
```

**Add Debug Logging:**
```python
import sys
print(f"[DEBUG] Variable value: {var}", file=sys.stderr)
```

**Direct Model Testing:**
```bash
cd python-backend
python -c "
from models.aspect_extractor import AspectExtractor
ae = AspectExtractor()
print(ae.extract('The battery life is amazing'))
"
```

---

## Database / Storage

Currently, the system uses **in-memory** storage:

- Frontend: `useState` for current results, `localStorage` for history
- Backend: No persistent database (stateless)

To add persistence:

```python
# python-backend/app.py
# Add SQLite, PostgreSQL, or similar

from flask_sqlalchemy import SQLAlchemy
db = SQLAlchemy(app)

class Review(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    text = db.Column(db.String(5000))
    aspects = db.Column(db.JSON)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
```

---

## Model Training & Evaluation

### Training Models

```bash
cd python-backend
python scripts/train_models.py
```

This will:
1. Download SemEval-2014 dataset
2. Fine-tune BERT for aspect extraction
3. Fine-tune RoBERTa for sentiment classification
4. Save models to `models/checkpoints/`
5. Print evaluation metrics

### Using Trained Models

Models are automatically loaded during Flask startup:

```python
# Models loaded from:
# python-backend/models/checkpoints/aspect_extractor/
# python-backend/models/checkpoints/sentiment_classifier/
```

To use different models:

```python
# app.py
aspect_extractor = AspectExtractor(
    model_path='./models/checkpoints/aspect_extractor'
)
sentiment_classifier = SentimentClassifier(
    model_path='./models/checkpoints/sentiment_classifier'
)
```

---

## Performance Optimization

### Frontend
- Use React.memo for components that don't need frequent updates
- Implement code splitting for lazy loading
- Cache results in localStorage
- Use proper TypeScript types to catch errors early

### Backend
- Batch processing for multiple reviews
- Model caching (loaded once on startup)
- Prediction caching (duplicate inputs return cached results)
- GPU acceleration (automatically used if available)

### Infrastructure
- CDN for static assets (Vercel handles this)
- Database indexing (if you add a database)
- API rate limiting (consider adding with Redis)

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests pass locally
- [ ] No console errors in browser
- [ ] Backend responds to health check
- [ ] Environment variables set correctly
- [ ] Dependencies installed and versions locked

### Deployment Steps

1. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Describe changes"
   git push origin main
   ```

2. **Deploy to Vercel:**
   - Go to vercel.com
   - Click "Import Project"
   - Select your GitHub repo
   - Vercel will auto-detect Next.js + Python stack
   - Click "Deploy"

3. **Post-Deployment:**
   - [ ] Visit production URL
   - [ ] Test `/api/analyze` endpoint
   - [ ] Check Vercel logs for errors
   - [ ] Monitor performance in Vercel dashboard

---

## Common Issues & Solutions

### Issue: "Models not found"
**Solution:**
```bash
python -m spacy download en_core_web_sm
# BERT/RoBERTa auto-download on first use
```

### Issue: "Port 3001 already in use"
**Solution:**
```bash
# Find and kill process
lsof -i :3001  # macOS/Linux
# Or change port in .env
PORT=3002 python app.py
```

### Issue: "CORS errors"
**Solution:** Check Flask CORS configuration:
```python
CORS(app)  # In app.py - enables all origins in dev
```

### Issue: "OOM (Out of Memory)"
**Solution:**
- Close other applications
- Use model quantization
- Consider serverless function for inference

### Issue: "Slow response times"
**Solution:**
- Check if models are fully loaded (watch startup logs)
- Use batch endpoint for multiple reviews
- Consider GPU acceleration on production

---

## Git Workflow

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and commit
git add .
git commit -m "Add new feature"

# Push to remote
git push origin feature/new-feature

# Create pull request on GitHub
# After review and approval, merge to main
git checkout main
git merge feature/new-feature
git push origin main

# Vercel will automatically deploy
```

---

## Documentation

- **README.md** - Complete project documentation
- **QUICKSTART.md** - Quick start guide
- **IMPLEMENTATION_SUMMARY.md** - What was built
- **DEVELOPMENT.md** - This file

---

## Resources

- **Next.js Docs**: https://nextjs.org/docs
- **Flask Docs**: https://flask.palletsprojects.com/
- **HuggingFace**: https://huggingface.co/transformers/
- **SpaCy**: https://spacy.io/
- **Vercel**: https://vercel.com/docs

---

## Contributing Guidelines

1. Write clear commit messages
2. Add comments for complex logic
3. Follow existing code style
4. Test locally before pushing
5. Update documentation if needed

---

Happy developing! 🚀
