# Deployment notes

The full Docker and Hugging Face Spaces write-up that used to sit in the main README, moved here unchanged on 13 Dec 2026. The short version is in `../DEPLOY.md`.


**Want a real, public URL to share for feedback?** See
[`DEPLOY.md`](../DEPLOY.md) — the quick-start version of what's below, plus a
Render walkthrough with no port gotcha, the current (post-fallback-work)
environment variable table, and the one real limitation (ephemeral SQLite
storage on most free tiers) neither deployment path below mentions on its
own.

## Docker — built and run locally, verified

The `Dockerfile` (`python:3.13-slim`, non-root user, `tesseract-ocr` installed via
apt for `app/models/ocr.py`, a `HEALTHCHECK` against the app's own `GET /health`)
was actually built and run on this machine, not just written:

```bash
docker build -t carepilot:latest .
docker run -d -p 8000:8000 --name carepilot-test carepilot:latest
curl http://localhost:8000/health
# {"status":"ok"}
docker stop carepilot-test && docker rm carepilot-test
```

Real results from that run: the build completed in `docker build`, `docker run`
started the container, `curl http://localhost:8000/health` returned
`{"status":"ok"}` with HTTP 200, and Docker's own `HEALTHCHECK` independently
reported `"Status":"healthy"` a few seconds later via `docker inspect`. The test
container was then stopped and removed — nothing was left running.

**Image size, honestly:** `docker images` reports **1.82 GB** for
`carepilot:latest`. That is not a placeholder number rounded down — it's real,
measured on this build, and it's large because the app's actual dependencies
are large: `docker history` shows the `pip install -r requirements.txt` layer
alone is **969 MB** (almost entirely `torch`==2.7.1 + `torchvision`==0.22.1 for
`app/models/cv_classifier.py`, plus `scikit-learn` for
`app/agents/verify.py`), and the `apt-get install tesseract-ocr libgl1
libglib2.0-0` layer is another **300 MB**. A multi-stage build doesn't shrink
this — the size is in the installed packages themselves, not build tooling
left behind. The one real lever (a CPU-only torch wheel from
`download.pytorch.org`'s `-cpu` index instead of the default PyPI wheel, which
bundles CUDA/cuDNN this app never uses on CPU-only inference) is a legitimate
follow-up but was deliberately not applied here, so this image installs
`requirements.txt` exactly as pinned, unmodified.

## Hugging Face Spaces (Docker SDK) — the fastest free path, documented, not yet pushed live

HF Spaces was chosen over AWS/Azure as the first deployment target because it's
free, requires no cloud account or billing setup, and takes a Dockerfile
directly — no translation to a different deploy format. AWS (ECS/App Runner)
and Azure (Container Apps) are both real options later, but both need a
billing-enabled account and more infrastructure config than a student project
demoing a working prototype needs on day one.

Real steps to deploy this repo's `Dockerfile` as-is:

1. On huggingface.co, create a new **Space** → SDK: **Docker** → visibility
   Public or Private as preferred.
2. Push this repo's contents (including `Dockerfile`) to the Space's own git
   remote (HF Spaces are themselves git repos):
   ```bash
   git remote add space https://huggingface.co/spaces/<your-username>/<space-name>
   git push space main
   ```
3. **The port detail that actually matters:** HF's Docker Spaces route
   incoming traffic to **port 7860 by default**, not 8000. This repo's
   `Dockerfile` uses `EXPOSE 8000` / `uvicorn ... --port 8000` to match the
   app's own documented local convention (`README.md` "Running it", above) —
   deliberately *not* rewritten to 7860, since 8000 is correct for local
   `docker run` and any non-HF host. Two ways to reconcile that with HF
   Spaces specifically, without changing the Dockerfile for every deploy
   target:
   - **Preferred — tell HF to use this Dockerfile's real port:** add an
     `app_port: 8000` line to the YAML metadata block at the very top of the
     *Space's* `README.md` (HF Spaces reads this block for `sdk`, `app_port`,
     etc. — it's separate from this repo's own `README.md`). That's a one-line
     config change on the Space side, and the Dockerfile stays identical to
     what was built and tested locally above.
   - **Alternative — match HF's default instead:** override the port at
     `docker build`/deploy time for HF specifically (e.g. a build arg or a
     Space-side `CMD` override binding `uvicorn` to `0.0.0.0:7860`), leaving
     `EXPOSE 7860` for that target. Not done here because it would make the
     Dockerfile diverge from the version actually build-tested above for no
     real benefit — `app_port: 8000` in the Space's `README.md` is the
     smaller, safer change.
4. HF's free CPU tier is enough to *run* this app (no GPU is used anywhere in
   the current pipeline — `app/models/cv_classifier.py`'s model isn't wired
   into `/assess` yet, see Progress above), but expect a slow first build: at
   969 MB, the `pip install` layer alone is the dominant cost, same as the
   local build timed above.
5. `ANTHROPIC_API_KEY` is never baked into the image (`.dockerignore` excludes
   `.env`); on HF Spaces it's set as a **Secret** in the Space's Settings, not
   committed anywhere. It is no longer required for `/triage` or `/assess` to
   work at all, unlike when this section was first written: both now fall
   back to a real, tested, zero-API deterministic backend
   (`DeterministicFallbackReasoningBackend`, `app/agents/triage.py`) when no
   key is configured, rather than returning a 503 — setting this key upgrades
   answer quality, it doesn't gate whether the app functions. The same is
   true of `BHASHINI_USER_ID`/`BHASHINI_API_KEY` (falls back to an offline
   English-ASR + English/Hindi/Telugu-TTS path, `app/adapters/offline_speech.py`)
   and `PHYSICIAN_CONSOLE_PASSCODE` (only the Physician Console itself needs
   it; the rest of the app works without it).

This documents the real steps; actually creating and pushing to a public Space
is a live deployment and — per `docs/DAILY_PROTOCOL.md`'s pre-authorization
rules — needs an explicit go-ahead first, so it wasn't done as part of this
session.
