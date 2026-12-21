Halal Export Pre-Check Assistant 1.0.0 (Docker package)

WHAT IT IS
  A pre-check for QA and export staff of Malaysian makers of meat-free biscuits and snacks. It compares a product file
  with the published Malaysian and Singapore requirements and shows what is met, missing or needs human review. It does
  not certify or approve any product, and its output is not a halal certificate or an export approval.

WHAT YOU NEED
  Windows 10/11 or macOS or Linux with Docker Desktop (or Docker Engine + Compose v2), about 3 GB of free disk space and
  an internet connection for the first run (PostgreSQL image; the official documents). Nothing else is installed.

FILES IN THIS FOLDER
  halal-precheck-images.tar.gz   the two images (backend, front end)
  docker-compose.yml             PostgreSQL 18 + backend + front end; only the front end is published, on 127.0.0.1:8501
  .env.example                   settings template (copy to .env)
  EULA.txt                       licence agreement (shown again on first launch)
  cosign.pub                     public key for the signatures
  *.bundle                       signatures of the images file and of docker-compose.yml
  CHECKSUM.txt                   SHA-256 of every file in this folder

1. CHECK THE FILES (optional but recommended; commands are in docs/release.md and below)
     Get-FileHash .\halal-precheck-images.tar.gz -Algorithm SHA256        (compare with CHECKSUM.txt)
     cosign verify-blob --key cosign.pub --bundle halal-precheck-images.tar.gz.bundle --insecure-ignore-tlog=true halal-precheck-images.tar.gz
     cosign verify-blob --key cosign.pub --bundle docker-compose.yml.bundle --insecure-ignore-tlog=true docker-compose.yml
   The signatures are not in a public transparency log (nothing is uploaded anywhere).

2. LOAD THE IMAGES
     docker load -i halal-precheck-images.tar.gz

3. FILL IN .env
     copy .env.example .env
   Open .env in a text editor and replace every CHANGE_ME (the file says how to generate each value).

4. FIRST START
     docker compose up -d
   Wait until "docker compose ps" shows all three services "healthy" (about a minute the first time). The database
   tables are created automatically. Then open  http://localhost:8501

5. FIRST LAUNCH IN THE BROWSER
   a. Read the licence and choose "I agree".
   b. Create the administrator account (name, email, password).
   c. Sign in. Without a key the program works in rules-only mode: statuses come from the rule checks only.

6. ADD YOUR OWN OPENAI KEY (optional)
   Sign in as the administrator > Settings > paste your key > Save. The key is used only to (1) turn the official
   documents into a search index (embeddings) and (2) write the plain-language explanations in the report. It is stored
   encrypted in the data volume with KEY_ENCRYPTION_SECRET, never shown again, never written to a log and never sent
   anywhere except to OpenAI. You pay OpenAI for what it is used for. "Remove saved key" deletes it.

7. DOWNLOAD THE OFFICIAL DOCUMENTS AND BUILD THE INDEX (needs the key from step 6)
     docker compose run --rm backend python -m scripts.setup_sources
   It downloads each listed source from its own official address (https, gov.my / gov.sg only), builds the index and
   lists the sources it skipped (for example the scanned S1 and web pages that are not PDFs). Run it again any time.

STOP / START / REMOVE
     docker compose stop            stop (data is kept)
     docker compose up -d           start again
     docker compose down            remove the containers (data volumes are kept)
     docker compose down -v         remove the containers AND all data (cannot be undone)

LIMITS
  Single computer, single team: the program refuses any address but localhost. It is not hardened for the internet.
  The integrity check stops a container whose files were changed ("Integrity check failed - this copy may have been
  modified."); it does not protect against someone who can rewrite the whole image. The signatures use a key made for
  this project, not a certificate authority; check cosign.pub against what the developer gave you in person.
