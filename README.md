# Ronit Patel — Portfolio

A single-page personal portfolio. No build step, no frameworks — pure HTML, CSS, and JavaScript in one `index.html`. Deployable to Vercel (or any static host) as-is.

## Projects featured

- **Pet Adoption Web App** — full-stack (React/TypeScript/Vite + Flask/SQLite, Dockerized). [Live demo](https://pet-adoption-web-app-production.up.railway.app/) · [Code](https://github.com/Rpatel43/Pet-Adoption-Web-App)
- **Underwater Robot — MATE ROV** — embedded C++ servo control. [Code](https://github.com/Rpatel43/underwater-robotics)
- **Model Rocket — UConn AIAA** — flight & ground-control software, MATLAB/Simulink sims. [Flight](https://github.com/Rpatel43/ferda) · [Ground Control](https://github.com/Rpatel43/ground-control)

## Files

| File | Purpose |
|------|---------|
| `index.html` | Entire site — markup + inline `<style>` + inline `<script>` |
| `resume.pdf` | Résumé, served in the on-page modal and as a download |

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

**Option A — dashboard (no CLI):** vercel.com → Add New → Project → drag this folder in. Framework Preset = *Other*, no build command.

**Option B — CLI:**

```bash
npm i -g vercel
vercel login
vercel --prod
```

Vercel serves `index.html` at the root and `resume.pdf` alongside it.
