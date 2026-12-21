# Halal Export Pre-Check Assistant 1.0.0

Docker package of a pre-check tool for QA and export staff at Malaysian makers of **meat-free biscuits and snacks**.
It compares a product file with the published Malaysian and Singapore requirements and shows, item by item, what is
**Met**, **Missing** or **Needs human review**.

> **Preparation only.** The app does not certify or approve any product. Its output is not a halal certificate
> and not an export approval.

## Requirements

- Windows 10/11, macOS or Linux with **Docker Desktop** (or Docker Engine with Compose v2)
- About **3 GB** of free disk space
- An internet connection for the first run (to fetch the PostgreSQL image and the official documents)
- Optional: your own **OpenAI API key**, for AI explanations and document search

Nothing else is installed on your computer.

## Files

| File | Purpose |
|---|---|
| `halal-precheck-images.tar.gz` | The two application images (backend and front end). Attached to the GitHub release. |
| `docker-compose.yml` | Runs PostgreSQL 18, the backend and the front end. Only the front end is published, on `127.0.0.1:8501`. |
| `.env.example` | Settings template; copy it to `.env` |
| `EULA.txt` | Licence agreement, also shown on first launch |
| `cosign.pub` | Public key for checking the signatures |
| `halal-precheck-images.tar.gz.bundle`, `docker-compose.yml.bundle` | Signatures of the images file and the compose file |
| `CHECKSUM.txt` | SHA-256 of every file in the release |

## Installation

### 1. Check the files (recommended)

```powershell
Get-FileHash .\halal-precheck-images.tar.gz -Algorithm SHA256   # compare with CHECKSUM.txt
cosign verify-blob --key cosign.pub --bundle halal-precheck-images.tar.gz.bundle --insecure-ignore-tlog=true halal-precheck-images.tar.gz
cosign verify-blob --key cosign.pub --bundle docker-compose.yml.bundle --insecure-ignore-tlog=true docker-compose.yml
```

On macOS or Linux, use `shasum -a 256 halal-precheck-images.tar.gz` instead of `Get-FileHash`.
The signatures are not recorded in a public transparency log; nothing is uploaded anywhere.

### 2. Load the images

```bash
docker load -i halal-precheck-images.tar.gz
```

### 3. Create your settings file

```powershell
copy .env.example .env      # Windows
```
```bash
cp .env.example .env        # macOS / Linux
```

Open `.env` in a text editor and replace every `CHANGE_ME`. The file explains how to generate each value.

### 4. Start the app

```bash
docker compose up -d
```

Wait until `docker compose ps` shows all three services as **healthy** (about a minute the first time).
The database tables are created automatically. Then open **http://localhost:8501**.

### 5. First launch in the browser

1. Read the licence and choose **I agree**.
2. Create the administrator account (name, email, password).
3. Sign in.

Without an API key the app runs in **rules-only mode**: every status comes from the rule checks, and the report
shows the clause reference for each item instead of retrieved passages.

### 6. Add your own OpenAI key (optional)

Sign in as the administrator, open **Settings**, paste your key and choose **Save**.

The key is used only to:

1. build a search index from the official documents (embeddings), and
2. write the plain-language explanations in the report.

It is stored **encrypted** in the data volume (using `KEY_ENCRYPTION_SECRET` from `.env`). It is never shown again,
never written to a log, and never sent anywhere except to OpenAI. You pay OpenAI for your own usage.
**Remove saved key** deletes it.

### 7. Download the official documents and build the index

Needs the key from step 6.

```bash
docker compose run --rm backend python -m scripts.setup_sources
```

This downloads each listed source from its own official address (HTTPS, `gov.my` and `gov.sg` only), builds the
index, and lists any sources it skipped (for example the scanned JAKIM manual and web pages that are not PDFs).
You can run it again at any time.

## Everyday commands

| Command | Effect |
|---|---|
| `docker compose stop` | Stop the app (data is kept) |
| `docker compose up -d` | Start it again |
| `docker compose down` | Remove the containers (data volumes are kept) |
| `docker compose down -v` | Remove the containers **and all data**. This cannot be undone. |

## Limits

- **One computer, one team.** The app accepts connections from `localhost` only and is not hardened for the
  internet.
- **Integrity check.** A container whose files were changed refuses to start with *"Integrity check failed - this
  copy may have been modified."* This does not protect against someone who can rewrite the whole image; the
  checksums and signatures above cover that.
- **Self-made signing key.** The signatures use a key made for this project, not one from a certificate authority.
  Compare `cosign.pub` with the copy the developer gave you directly.
- **Certificates.** The app checks that the details you enter are complete and consistent. It cannot confirm that a
  certificate is genuine; verify it on the Malaysia Halal Directory, as the report explains.
- **Sources.** Some official sources cannot be downloaded automatically; rules that rely on them show
  *"Passage not retrieved"*.

## Licence

Free to use for personal, educational or evaluation purposes under the terms in `EULA.txt`. No modification,
reverse-engineering or redistribution. The source code is not published.

© 2026 Jehan Azmin. All rights reserved.
