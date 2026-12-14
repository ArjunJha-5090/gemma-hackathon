<p align="center"><img src=".github/banner.svg" alt="StealthScrub AI: local PII and secret redaction" width="100%"/></p>

<p align="center">
<a href="https://gemma-hackathon.vercel.app"><img src="https://img.shields.io/badge/Live_site-ff7ab0?style=for-the-badge&logo=vercel&logoColor=140b22" alt="Live site"/></a> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/> <img src="https://img.shields.io/badge/Gemma_2-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemma_2"/> <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>
</p>

# StealthScrub AI

**Scrub secrets and personal data out of text, logs and screenshots before they leave your machine.** No cloud: the regex engine, OCR and the Gemma 2 model all run locally.

Built for the Gemma hackathon.

## What it catches

| Kind | Examples |
|---|---|
| 🔑 API keys & tokens | Stripe `sk_live_…`, GitHub `ghp_…`, AWS `AKIA…`, Google `AIzaSy…`, OpenAI `sk-…`, Slack `xox…`, JWTs, `Bearer` tokens |
| 🔒 Credentials | `password=…`, private SSH/PGP keys, passwords inside `postgres://` / `mongodb://` / `redis://` URLs |
| 🪪 Personal data | Context-aware detection by **Gemma 2 (2B)** running on Ollama, for what regex can't see |
| 🖼️ Screenshots | Images go through **Tesseract OCR** first, then the same pipeline |

## How it works

```
text / .log / image ──► OCR (Tesseract, images only) ──► fast regex engine ──► Gemma 2 2B via Ollama ──► redacted output
```

- `POST /api/scrub`: the full pipeline (regex + Gemma)
- `POST /api/scrub-fast`: regex only, instant
- `GET  /api/health`: checks the server and the Ollama connection
- Web UI: `/`, `/dashboard`, `/history`, `/security-logs`, `/settings`, `/docs`

## Run it

```bash
ollama pull gemma2:2b   # needs Ollama running
npm install
npm start               # http://localhost:3005
```

Optional env: `PORT`, `OLLAMA_HOST` (default `http://localhost:11434`), `OLLAMA_MODEL` (default `gemma2:2b`).

---

<p align="center"><sub>Built by <a href="https://github.com/ArjunJha-5090">Arjun Jha</a> · pixel banner from my <a href="https://github.com/ArjunJha-5090/ArjunJha-5090">profile</a></sub></p>
