# 🚀 LIVARIX AI — Complete Deployment Guide
## Step-by-Step: From Files to Live Website

---

## 📁 FILE STRUCTURE

```
livarix-ai/
├── index.html              ← Main app (login + dashboard)
├── src/
│   ├── styles/
│   │   └── main.css        ← All styling
│   └── utils/
│       ├── api.js          ← HuggingFace API connection
│       ├── report.js       ← Free HTML + Premium PDF reports
│       └── app.js          ← App logic (login, tabs, scan flow)
└── DEPLOY_GUIDE.md         ← This file
```

---

## STEP 1 — Upload to GitHub

1. Go to https://github.com and sign in (Ashvant's account)
2. Go to the repo: `github.com/ashvantnarayany-collab/livarix-ai`
3. **Delete or replace** old `src/` files with these new ones:
   - Upload `index.html` → root of repo
   - Upload `src/styles/main.css`
   - Upload `src/utils/api.js`
   - Upload `src/utils/report.js`
   - Upload `src/utils/app.js`

**How to upload on GitHub:**
- Click "Add file" → "Upload files"
- Drag all files / folders
- Commit message: `feat: Livarix AI v2 - lung & liver detection with PDF reports`
- Click "Commit changes"

---

## STEP 2 — Verify Vercel Auto-Deploys

Since you already have Vercel connected to this GitHub repo:
1. Go to https://vercel.com → Your project `livarix-ai`
2. After pushing to GitHub, Vercel will **auto-redeploy** within ~60 seconds
3. Visit https://livarix-ai.vercel.app to test

**If it doesn't auto-deploy:**
- Go to Vercel Dashboard → `livarix-ai` project
- Click "Redeploy" → "Redeploy" (no changes)

---

## STEP 3 — Set Up HuggingFace Space (AI Model)

Your HF Space: `https://huggingface.co/spaces/2k22cse013/oncoscan-api`

### 3a. Unzip your model files
```
lung_best_pth.zip   → extract → lung_best.pth
liver_best_pth.zip  → extract → liver_best.pth
```

### 3b. Upload models to HuggingFace Space
1. Go to your HF Space: https://huggingface.co/spaces/2k22cse013/oncoscan-api
2. Click "Files" tab
3. Upload `lung_best.pth` and `liver_best.pth`

### 3c. Create/Update `app.py` in your HF Space

Create this file in your HF Space:

```python
import gradio as gr
import torch
import torch.nn as nn
from torchvision import transforms, models
from PIL import Image
import numpy as np

# ── Load models ──
device = torch.device("cpu")

def load_model(path, num_classes=2):
    model = models.efficientnet_b0(weights=None)
    model.classifier[1] = nn.Linear(model.classifier[1].in_features, num_classes)
    state = torch.load(path, map_location=device)
    # Handle various checkpoint formats
    if "model_state_dict" in state:
        model.load_state_dict(state["model_state_dict"])
    elif "state_dict" in state:
        model.load_state_dict(state["state_dict"])
    else:
        model.load_state_dict(state)
    model.eval()
    return model

try:
    lung_model  = load_model("lung_best.pth")
    liver_model = load_model("liver_best.pth")
    print("✅ Both models loaded successfully")
except Exception as e:
    print(f"⚠️ Model load error: {e}")
    lung_model  = None
    liver_model = None

# ── Preprocessing ──
transform = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
])

LUNG_CLASSES  = ["Normal / No Malignancy", "Lung Cancer Detected"]
LIVER_CLASSES = ["Normal / No Malignancy", "Liver Cancer Detected"]

def predict(image, model, classes):
    if model is None:
        return {"error": "Model not loaded"}, 0.0
    img = Image.fromarray(image).convert("RGB")
    x   = transform(img).unsqueeze(0).to(device)
    with torch.no_grad():
        logits = model(x)
        probs  = torch.softmax(logits, dim=1)[0]
    idx   = probs.argmax().item()
    conf  = probs[idx].item()
    label = classes[idx]
    prob_dict = {cls: float(p) for cls, p in zip(classes, probs)}
    return label, conf, prob_dict

def predict_lung(image):
    label, conf, probs = predict(image, lung_model, LUNG_CLASSES)
    return {
        "label": label,
        "confidence": conf,
        "probabilities": [{"cls": k, "val": v} for k, v in probs.items()]
    }

def predict_liver(image):
    label, conf, probs = predict(image, liver_model, LIVER_CLASSES)
    return {
        "label": label,
        "confidence": conf,
        "probabilities": [{"cls": k, "val": v} for k, v in probs.items()]
    }

# ── Gradio Interface ──
with gr.Blocks(title="Livarix AI - OncOScan API") as demo:
    gr.Markdown("# Livarix AI — OncOScan API\nCancer detection API for lung and liver scans.")
    
    with gr.Tab("Lung"):
        lung_in  = gr.Image(label="Upload Lung Scan")
        lung_out = gr.JSON(label="Result")
        gr.Button("Predict").click(predict_lung, lung_in, lung_out)
    
    with gr.Tab("Liver"):
        liver_in  = gr.Image(label="Upload Liver Scan")
        liver_out = gr.JSON(label="Result")
        gr.Button("Predict").click(predict_liver, liver_in, liver_out)

demo.launch()
```

### 3d. Create `requirements.txt` in HF Space:
```
torch
torchvision
gradio
Pillow
numpy
```

---

## STEP 4 — Test Login

1. Open https://livarix-ai.vercel.app
2. Enter:
   - **User ID:** `123`
   - **Password:** `123`
3. Click "Sign In"

---

## STEP 5 — Test a Scan

1. Click "New Scan"
2. Choose "Lung Cancer" or "Liver Cancer"
3. Fill in patient details (optional)
4. Upload any chest X-ray or liver scan image
5. Click "Analyze with Livarix AI"
6. Wait for result
7. Click:
   - "Generate Free Report" → Opens HTML report in new tab
   - "Generate Premium Report" → Downloads PDF file

---

## STEP 6 — Toggle Free/Premium

- Click "Upgrade to Premium" button in the navbar to switch plan
- Premium unlocks full PDF report with TNM staging, diet, referrals
- Default: Free Plan (both accessible with demo login for testing)

---

## 🎨 REPORT COLORS

| Cancer Type | Color Scheme |
|---|---|
| Lung Cancer | Blue (#0EA5E9 / #0369A1) |
| Liver Cancer | Amber (#F59E0B / #92400E) |

---

## 🔧 IF SOMETHING BREAKS

### PDF not downloading?
- pdfmake loads from CDN — needs internet connection
- Check browser console for errors (F12 → Console)

### API not working?
- App automatically falls back to simulation
- Check HF Space is running: https://huggingface.co/spaces/2k22cse013/oncoscan-api

### CSS not loading?
- Make sure `src/styles/main.css` path is correct relative to `index.html`
- In GitHub, ensure the folder structure matches exactly

### Vercel shows old version?
- Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Or open in incognito tab

---

## 📦 MODEL FILES — What to do with .pth zips

```
Step 1: Unzip lung_best_pth.zip  → you get lung_best.pth
Step 2: Unzip liver_best_pth.zip → you get liver_best.pth
Step 3: Upload both .pth files to your HF Space (Files tab)
Step 4: The app.py above will load them automatically
Step 5: Your HF Space URL is the API endpoint used in api.js
```

The app.py handles:
- EfficientNet-B0 architecture (change if your model is different)
- Both checkpoint formats (.pth with/without state_dict key)
- JSON response that Livarix AI frontend reads

---

## 🌐 LIVE URLS

| Service | URL |
|---|---|
| Frontend | https://livarix-ai.vercel.app |
| HF Space API | https://huggingface.co/spaces/2k22cse013/oncoscan-api |
| GitHub Repo | https://github.com/ashvantnarayany-collab/livarix-ai |

---

Built by **Ashvant Narayan Y** (Founder, AI/ML) & **Dhivesh Y S** (Co-founder, Business)  
Livarix AI v2.1 — AI Cancer Detection & Reporting
