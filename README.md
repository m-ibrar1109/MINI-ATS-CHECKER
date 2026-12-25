# Mini ATS Resume Checker

A production-ready, 100% client-side ATS (Applicant Tracking System) resume checker built with **React**, **Vite**, **TypeScript**, and **Tailwind CSS**.

Check your resume's compatibility against any job description instantly — no backend, no paid APIs, no data leaves your browser. Everything runs locally and securely.

---

## ✨ Features

### 🎯 Real ATS Scoring Engine
A modular, zero-dependency text-analysis engine (`src/utils/atsEngine.ts`) that calculates a **0–100 Overall Score** using weighted categories:

| Category | Weight | What it measures |
|----------|--------|------------------|
| **Keyword Match** | 45% | Tokenization, stopword removal, keyword & bigram extraction, exact match + TF-IDF / cosine similarity |
| **Skills Coverage** | 25% | Detection of technical & soft skills from a curated dictionary (`src/data/skills.ts`) |
| **Structure & Contact** | 15% | Email, phone, LinkedIn/GitHub, and standard ATS headings (Summary, Education, Experience, Projects, Skills) |
| **Impact & Action Verbs** | 15% | Measurable metrics (numbers, `%`, `$`, multipliers) and strong action verbs |

### 📊 Results Dashboard
- **Animated Circular Score Gauge** (0–100) with rating tiers (Strong Match, Good Match, Needs Work, Weak Match)
- **Category Breakdown Bars** with exact weighted scores
- **Keyword Comparison Panel**: matched keywords (emerald pills) vs. missing keywords (rose pills) with live filter/search
- **Actionable Recommendations**: dynamic, specific tips generated from the actual analysis
- **Export**: Print / Save PDF report (`@media print` styling) + Copy Summary to clipboard

### 📁 Inputs
- **Resume**: large textarea + drag-and-drop / file upload for `.txt` and `.pdf` (via `pdfjs-dist`, with graceful fallback error handling)
- **Job Description**: large textarea with live word count
- **Load Sample** button: realistic AI/CS student resume + matching internship JD for one-click testing
- **Clear** button & primary **Analyze Resume** button

### 🎨 Design
- Clean, minimal, Apple-inspired interface with **glassmorphism cards**
- **Light & Dark mode** (saved in `localStorage`)
- High-contrast palette: crisp white/slate (light), royal obsidian/deep navy (dark)
- Status accents: **emerald** (good), **amber** (needs work), **rose** (missing/weak)
- Smooth hover/score transitions via **framer-motion**

---

## 🛠 Tech Stack

- **React 19** — UI framework
- **Vite 8** — build tool
- **TypeScript 7** — type safety
- **Tailwind CSS 4** — styling
- **pdfjs-dist** — client-side PDF text extraction
- **framer-motion** — animations
- **lucide-react** — icons

---

## 📥 Local Setup

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev

# 3. Open http://localhost:5173
```

### Production Build

```bash
npm run build
npm run preview
```

The `dist/` folder can be deployed to any static host (Netlify, Vercel, GitHub Pages, etc.).

---

## 🧠 How the Scoring Algorithm Works

### 1. Keyword Match (45%)
1. Tokenize the JD and resume (lowercase, remove punctuation & common stopwords).
2. Extract important single keywords **and** bigrams from the JD.
3. Compare against the resume's tokens/bigrams.
4. Compute a combined score: exact match ratio (70%) + TF-IDF / cosine similarity of bigrams (30%).

### 2. Skills Coverage (25%)
- Scan the JD against a curated dictionary of technical & soft skills.
- Calculate the percentage of JD-required skills found in the resume.

### 3. Structure & Contact (15%)
- Check for email, phone number, LinkedIn/GitHub links.
- Check for standard ATS headings: Summary, Education, Experience, Skills, Projects.
- Weighted point allocation for each present element.

### 4. Impact & Action Verbs (15%)
- Count measurable metrics (`%`, `$`, numbers, multipliers).
- Detect strong action verbs (built, led, optimized, etc.).
- Score = min(100, metrics × 10 + verbs × 5).

### Overall Score
```
Overall = (Keyword × 0.45) + (Skills × 0.25) + (Structure × 0.15) + (Impact × 0.15)
```

---

## 📁 Project Structure

```
src/
├── components/
│   ├── Header.tsx          # Top header with theme toggle, Load Sample, Clear
│   ├── InputPanel.tsx      # Resume & JD inputs, file upload, analyze button
│   ├── ScoreGauge.tsx      # Animated circular score gauge
│   ├── BreakdownBars.tsx   # Category score breakdown bars
│   ├── KeywordChips.tsx    # Matched/missing keyword pills + filter
│   └── Recommendations.tsx # Actionable tips from analysis
├── data/
│   ├── skills.ts           # Curated skill dictionary & action verbs
│   └── samples.ts          # Realistic sample resume & JD
├── hooks/
│   └── useTheme.tsx        # Light/dark theme management
├── utils/
│   └── atsEngine.ts        # Core scoring & text processing engine
├── App.tsx                 # Main app layout & state
├── main.tsx                # React entry point
└── index.css               # Tailwind & global styles
```

---

## 🔒 Privacy

All processing happens **entirely in your browser**. No resume data, job descriptions, or analysis results are ever sent to a server. Safe for sensitive or confidential job applications.

---

## 📝 License

MIT — free to use, modify, and distribute.
