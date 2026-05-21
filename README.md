# AWS Cloud Practitioner Practice Quiz - Set 2 (CLF-C02)

A free, static, mobile-friendly practice quiz for the **AWS Certified Cloud Practitioner** exam.
**101 questions** with multiple-choice and multi-select support, instant feedback, explanations
for every question, score tracking, and a review screen.

No backend, no build step — it's just HTML, CSS, JavaScript, and a JSON file. Perfect for free
hosting on **GitHub Pages**.

---

## Features

- 101 CLF-C02 style questions (this set was generated from `patreon AWS-1.pdf`)
- Single-answer and "Choose two" questions
- Instant feedback (Practice mode) or end-of-quiz results (Exam mode)
- Explanation for every question
- Configurable quiz length (10 / 20 / 30 / 50 / all)
- Shuffle questions and shuffle answer options
- Score tracker + progress bar
- End-of-quiz review with correct vs. selected answers
- Retry only the questions you got wrong
- Responsive layout (works on phone, tablet, desktop)
- Light & dark themes via `prefers-color-scheme`

---

## Project structure

```text
aws-quiz-2/
├── index.html       # Main page
├── style.css        # Styling
├── script.js        # Quiz logic
├── questions.json   # 101 questions with explanations
├── .nojekyll        # Tells GitHub Pages to skip Jekyll processing
└── README.md
```

---

## Run it locally

Because the app loads `questions.json` with `fetch()`, opening `index.html` directly
from your file system (`file://`) **will not work** in most browsers. Run a tiny
local server instead.

### Option A — Python (already installed on most systems)

```bash
cd aws-quiz-2
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

### Option B — Node.js

```bash
cd aws-quiz-2
npx serve .
```

### Option C — VS Code / Cursor "Live Server" extension

Right-click `index.html` → **Open with Live Server**.

---

## Deploy to GitHub Pages (free)

### 1. Create a GitHub repository

1. Go to <https://github.com/new>
2. Name it (e.g. `aws-quiz-2`)
3. Set it to **Public**
4. Don't add a README/.gitignore/license (we already have files locally)
5. Click **Create repository**

### 2. Push your code

Open a terminal **inside the `aws-quiz-2` folder** and run:

```bash
git init
git add .
git commit -m "Initial commit: AWS Cloud Practitioner Practice Quiz - Set 2"
git branch -M main
git remote add origin https://github.com/<YOUR-USERNAME>/<REPO-NAME>.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. In the repo, go to **Settings** → **Pages**
2. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`, folder `/ (root)`
3. Click **Save**

After about 30–60 seconds your site will be live at:

```text
https://<YOUR-USERNAME>.github.io/<REPO-NAME>/
```

---

## Editing or adding questions

All questions live in `questions.json`. Each entry uses this shape:

```json
{
  "id": 1,
  "question": "Question text...",
  "options": {
    "A": "Option A text",
    "B": "Option B text",
    "C": "Option C text",
    "D": "Option D text"
  },
  "correctAnswer": ["C"],
  "explanation": "Why C is correct..."
}
```

- `correctAnswer` is always an **array** — use multiple letters for "Choose two": `["A", "C"]`.
- The number of options is flexible (4 or 5 are common).
- After editing, just commit and push — GitHub Pages re-deploys automatically.

---

## Important note about answers

The source PDF for this set (`patreon AWS-1.pdf`) **did not include correct-answer markers** —
only questions and options. The correct answers and explanations in `questions.json` were
determined from standard AWS Cloud Practitioner (CLF-C02) knowledge and verified against the
commonly published CLF-C02 question bank. They should be very reliable but, as with any
study tool, always cross-check key answers with the official
[AWS documentation](https://docs.aws.amazon.com/) and the
[official CLF-C02 exam guide](https://aws.amazon.com/certification/certified-cloud-practitioner/).

---

## Disclaimer

This is a study tool. Passing this quiz does not guarantee passing the real exam.
"AWS" and the AWS service names are trademarks of Amazon.com, Inc.
This project is not affiliated with or endorsed by AWS.
