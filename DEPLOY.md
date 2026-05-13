# ⚠️ IMPORTANT — Read Before Deploying

## Critical: Push FILES not the FOLDER to GitHub

When you extract the ZIP, you get a folder called `teacher-report-builder-gemini`.
You must push the CONTENTS of that folder to GitHub root — NOT the folder itself.

### Correct GitHub structure:
```
your-repo/
├── src/
│   ├── App.jsx
│   └── main.jsx
├── api/
│   └── gemini.js
├── index.html          ← must be at ROOT
├── package.json        ← must be at ROOT
├── vite.config.js      ← must be at ROOT
├── vercel.json         ← must be at ROOT
└── server.js
```

### Wrong structure (will fail):
```
your-repo/
└── teacher-report-builder-gemini/   ← DON'T push the folder
    ├── src/
    ├── index.html
    └── ...
```

### Steps:
```bash
# 1. Extract the ZIP
# 2. Go INSIDE the extracted folder
cd teacher-report-builder-gemini

# 3. Init git from INSIDE the folder
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Vercel Environment Variable:
```
GEMINI_API_KEY = AIzaSy-YOUR-KEY-HERE
```
