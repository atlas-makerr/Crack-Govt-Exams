# Crack Govt Exam: clickable prototype

Static site, no build step: `index.html` + `assets/`.

## Deploy on Vercel
**Option A, no terminal:** go to vercel.com/new, choose "Deploy" from a folder upload (or drag this folder into the Vercel dashboard), keep the framework preset as "Other", and deploy.

**Option B, CLI:**
```
npm i -g vercel
cd Crack-Govt-Exams
vercel --prod
```
Framework preset: Other. Build command: none. Output directory: `.` (this folder).

**Option C, GitHub:** push this folder to a repo, then import the repo at vercel.com/new (preset "Other").

## Using it
- Each screen has its own link: `/#s1` … `/#s11`, `/#s7a`, `/#s7b`, `/#s8b`.
- Tap inside the phone, use the screen chips, or the arrow keys.
- Interactive: recall quiz (S3), exam chips (S5), listen play/pause (S8b), flashcard reveal and grading (S9), plan picker (S7b), Pro pass countdown (S11).
