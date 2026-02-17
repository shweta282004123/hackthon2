# 🎓 Adaptive STEM Tutor

An AI-powered adaptive tutor that generates STEM questions, evaluates answers, and adjusts difficulty dynamically based on student performance.

## Features
- 5 subjects: Mathematics, Physics, Chemistry, Biology, Computer Science
- Adaptive difficulty (Easy / Medium / Hard) — auto + manual
- Mistake analysis with reasoning
- Weak topic tracking
- Hint system
- Accuracy ring & streak tracking

---

## 🚀 Deploy on Netlify (Step by Step)

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/stem-tutor.git
git push -u origin main
```

### 2. Connect to Netlify

1. Go to [netlify.com](https://netlify.com) → Log in
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** → Select your `stem-tutor` repo
4. Build settings are auto-detected from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **"Deploy site"**

### 3. Add API Key (IMPORTANT)

1. Netlify Dashboard → Your Site → **Site configuration**
2. Go to **Environment variables** → **Add a variable**
3. Add:
   - Key: `ANTHROPIC_API_KEY`
   - Value: `sk-ant-xxxxxxxxxxxxxxxx` (your key from console.anthropic.com)
4. Click **Save** → then **Trigger deploy** → **Deploy site**

---

## 💻 Run Locally

```bash
npm install
npm run dev
```

> For local dev, create a `.env` file:
> ```
> ANTHROPIC_API_KEY=sk-ant-your-key-here
> ```
> And install netlify-cli: `npm i -g netlify-cli` then run `netlify dev`

---

## 📁 Project Structure

```
stem-tutor/
├── index.html                  ← Entry HTML (links to src/main.jsx)
├── netlify.toml                ← Netlify build config
├── vite.config.js              ← Vite config
├── package.json
├── public/
│   └── favicon.svg
├── netlify/
│   └── functions/
│       └── claude.js           ← Serverless API proxy (keeps key secret)
└── src/
    ├── main.jsx                ← React entry point
    └── App.jsx                 ← Full tutor application
```
