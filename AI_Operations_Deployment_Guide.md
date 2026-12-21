# AI Operations Center
## Complete phased deployment runbook

**Prepared for John Widmaier · December 20, 2026 · Revision 3: Arch Linux deployment + executive milestone roadmap**

**Target:** a privately operated, self-hosted, single-owner AI operations suite backed by cloud model APIs that works while you are offline. It performs research, decomposes objectives, manages a task and prospect pipeline, triages email, drafts and publishes approved professional social content, reads and schedules calendar events, produces business/household reports, and commissions software changes in isolated GitHub runners.

This guide accompanies **business-orchestrator.zip**. The ZIP is the implementation: you do not need to write the queue, dashboard, approval system, provider adapters, scheduler or sample engineering workflow yourself. The guide is sequential; complete each acceptance gate before continuing. Part I (Phases 0–8) is the implemented deployment. Part II (Phases 9–15, appended after the reference documentation) is the executive operating model roadmap: these future features are explicitly not included in the current application.

**Important scope and verification:** this is deployable reference software for one owner, one authorized Gmail account, one selected Google Calendar, one LinkedIn member account, and one owned GitHub development repository. All connectors execute real provider requests in live mode; the mock mode is deliberately separate. It is not an already provisioned home-server service, a commercial multi-tenant SaaS, a replacement for accounting software, or blanket automation of every external service. It does not autonomously send unsolicited bulk outreach, buy things, execute financial transactions, sign agreements, delete records, or deploy production software. Social publishing is text-only LinkedIn; direct messages, private analytics, Instagram/Facebook/TikTok, Outlook, additional CRMs and separate business accounts need their own authorized adapters. External credentials, API approvals and billing are account-dependent. The 22 offline application tests, sample repository test, and local worker/dashboard HTTP smoke test were run successfully, but Docker on widma-server, real OpenAI/Google/LinkedIn/Telegram/GitHub integrations, Tailscale and the encrypted off-site backup service have not been provisioned or live-tested on your server or accounts. For this revision, the 22 application tests and sample repository test were re-run successfully; Compose YAML and resource settings, the configurable host health check, shell syntax, mocked backup success/failure sequencing, and the Eastern-time systemd schedule were also checked locally; the live acceptance gates remain mandatory. No guide can guarantee zero troubleshooting when third-party services and OAuth approvals are involved; the live acceptance gates and recovery procedures below are designed to expose those issues before you rely on the system.

---

# Read this first: the architecture and costs

## What runs where

```text
Windows laptop / iPhone (private access)
            |
            | SSH tunnel or Tailscale + application password
            v
widma-server — existing Arch Linux home server (CPU only; always on)
  Docker Compose
  +-- dashboard (Gunicorn / Python; loopback-only port)
  +-- worker (scheduler, planner, review, provider adapters)
  +-- SQLite WAL state, audit, task ledger, prospect pipeline
  +-- local backup + encrypted off-site backup + systemd health monitor
            |
            +--> OpenAI Responses API: hosted model inference
            |    GPT-6.2 Sol: routine work
            |    GPT-6.3 Astra: research/planning/review
            |
            +--> Gmail / Google Calendar: scoped OAuth
            +--> LinkedIn Posts API: authorized publishing
            +--> GitHub Actions: isolated Codex engineering
            +--> Telegram: status alerts, not private content
```

There is **no GPU purchase, GPU instance or local model deployment**. The AI vendor hosts the weights and inference. Your existing Arch server, widma-server, runs only the dashboard, API, orchestration logic, database, scheduler and lightweight workers. GitHub provides temporary engineering compute. No additional VM, Kubernetes cluster or managed database is required. Optional AWS S3 stores encrypted backups only; it does not run the application.

The business operating system is intentionally **deterministic around probabilistic models**. Python, not an LLM, owns schedules, permissions, state transitions, recipient selection, provider URLs, approval status, duplicate checks and cost counters. Models reason within bounded assignments. The objective planner generates up to four child tasks, the reviewer can request up to two read-only follow-ups, and the second review closes the objective while reporting unresolved gaps. The individual assignment is delegated automatically; anything that writes outside the suite requires approval of its exact payload. This is more resilient than giving one AI unrestricted credentials and telling it to operate forever.

Home-server boundaries: the Docker project is named widma-ai-ops, uses a dedicated bridge network and separate /opt/ops data, and publishes its dashboard only on 127.0.0.1:18780. Container process port 8080 stays internal. Conservative CPU, memory, PID and log limits are provided; inspect headroom first and adjust only if justified. Do not attach the Docker socket, host networking, Home Assistant data, network-cabinet credentials, or any other household service volumes. A shared host is not equivalent to a separate security VM: the Docker daemon/root and LAN remain trust boundaries. For sensitive business/customer data requiring strong network segregation, use a dedicated home-server VM or VLAN and reviewed outbound controls before adding accounts. Never expose the dashboard or forward its port on your router.

Why SQLite? For a single owner and one worker, a WAL database with atomic transactions and backups is simpler and cheaper than Postgres/Redis/Temporal. It does not require a second server or managed database. When you actually need high availability, separate workers or tenant isolation, migrate the queue/state to Postgres and adopt a durable workflow engine. Do not run two replicas of this worker against one database.

## What each phase delivers

| Phase | Function upon passing gate | Cumulative estimated monthly spend* |
|---|---|---:|
| 0 | Offline tests and local sandbox | $0 |
| 1 | Always-on home-server dashboard, queue and local backup (mock mode) | $0–$2 |
| 2 | Real AI tasks and source-backed research | $2–$10 |
| 3 | Scheduled research capability, lead pipeline, deterministic CSV analysis | $5–$25 |
| 4 | Gmail triage, approved replies | $7–$30 |
| 5 | Calendar/life operations and social publishing | $10–$40 |
| 6 | Autonomous software changes in isolated cloud CI | $30–$130 |
| 7 | Multi-step objective delegation, review, one bounded revision | $45–$170 |
| 8 | Continuous operations, mobile review, off-site backup/recovery, alerts | $51–$203 |

*Steady-state illustrative monthly cost at moderate volume after each phase, not a subscription commitment or cap. Ranges cumulatively add the stated planning estimates for the phases. Existing server, internet service and power baseline are already paid for; a $0–$2/month incremental power allowance is an assumption, not a measurement. Phase 8 adds ~$1–$5/month for an encrypted small off-site backup repository and $0–$8/month for optional private networking depending on plan. Taxes, paid data subscriptions, separate Google Workspace/GitHub plans, credit purchases and account-specific review fees are excluded. AI consumption remains the main variable. No cloud-server rental, no extra GPU or local model hosting.*

**Expected startup cash:** $0 for existing compute infrastructure. Roughly $20–$40 of API credits if applicable once Phase 2 starts. Optional off-site storage and networking charges accrue only when configured.

## Price assumptions (provider documentation and explicitly labeled estimates)

| Item | Planning rate |
|---|---:|
| Existing Arch server | $0 incremental hosting rental |
| Marginal electricity | $0–$2/month illustrative; check measured power and your utility rate |
| Optional AWS S3 Standard (US East N. Virginia, encrypted backup repository) | ~$0.023/GB-month + requests/restore transfer as applicable |
| Off-site backup allowance | $1–$5/month for a small retained repository; monitor actual stored size and requests |
| GPT-6.2 Sol standard short-context | $2/1M input; $10/1M output |
| GPT-6.3 Astra standard short-context | $8/1M input; $40/1M output |
| OpenAI web search | $0.01/call + search-content model tokens |
| GitHub baseline Linux hosted compute beyond included allowances | $0.006/min (confirm runner SKU/plan) |
| GitHub excess artifact/package storage | $0.25/GB-month |
| Tailscale Personal for eligible personal use | $0 |
| Tailscale Standard for business use | $8/user/month |

Sources: [AWS S3 pricing](https://aws.amazon.com/s3/pricing/), [AWS regional storage cost example](https://docs.aws.amazon.com/pdfs/whitepapers/latest/amazon-emr-migration-guide/amazon-emr-migration-guide.pdf), [OpenAI API pricing](https://developers.openai.com/api/docs/pricing), [Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol), [GitHub runner rates](https://docs.github.com/en/billing/reference/actions-runner-pricing), [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [Tailscale pricing](https://tailscale.com/pricing). Rates as checked for the December 20, 2026 planning estimate; recheck at purchase. Long-context requests and other service tiers can differ.

**Concrete cost examples**, using standard rates and ignoring caching or discounts:

- Routine job: 8,000 input + 2,000 output Sol tokens = $0.036.
- Research job: 25,000 input (including search content) + 4,000 output Astra tokens + 8 web calls = $0.44. Actual extensive jobs may cost multiple dollars.
- Objective: planner, two research tasks, two routine tasks, review = roughly $1.70 with two $0.36 Astra planning/review calls and the illustrated jobs; the extra revision pass adds cost.
- Coding: a request consuming 300,000 aggregate input + 20,000 output Astra-equivalent tokens across several short-context requests costs roughly $3.20; 1M input + 50,000 output costs ~$10. A single long-context request can have higher rates. Codex uses its own configured model and consumes the separate coding project's balance; these aren't promised per-job rates. A 20-minute baseline paid runner adds ~$0.12 before applicable inclusion.
- Off-site backup: 10 GB of stored S3 Standard data × $0.023 = $0.23/month storage, plus request costs. Repository retention, versioning, download/restore traffic or other AWS usage can increase this.
- Electricity: if average incremental draw were 5 W, 24 × 30 days × 0.005 kW = 3.6 kWh/month. Multiply by your actual utility rate; the server is already running, so count only additional draw.
- Example full month: hosting $0 + additional electricity $1 + off-site backup $3 + optional private networking $8 + 20 research reports $8.80 + 100 routine runs $3.60 + 12 objectives $20.40 + 8 coding jobs at $5 each $40 + runner overages ~$1 = **$85.80/month**. Do not count research or routine runs inside objectives twice. Set a higher reserve before increasing volume.

**Budget controls:** app defaults limit model submission count to 12/day, concurrent requests to 2, write attempts to 5/day, max output tokens to 2,500 (research 6,000), bounded web calls to 8 per research invocation and queued jobs to 100. These are workload controls, **not an exact dollar spending limit**. A single request may receive substantial input tokens or continue after local interruption. Coding uses a separate project and GitHub job timeout. Review actual provider usage. Project budgeting and alerts are not necessarily hard API cutoffs; if prepaid billing is available, turn off auto-recharge until you understand consumption. [Prepaid billing](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing).

---

# Phase 0 — Prepare locally and verify on widma-server

**Goal:** use your existing Arch Linux server and Docker to inspect/test the actual application before setting up live APIs. No model inference occurs locally.

**Time:** ~20–30 minutes. **Incremental cost:** $0, apart from the existing server's normal operation. Pulling/building a CPU container requires ordinary internet access, but the tests themselves run offline.

## 0.1 Download and transfer the files

Download the updated ZIP to your Windows PC (or another computer from which you normally administer widma-server). Keep the ZIP unmodified for rollback and keep a PC copy of the extracted files for the Google/LinkedIn browser consent helpers and engineering repository later. There is no need for a Windows-hosted app, local GPU or Windows Docker Desktop.

**On your own Windows PC — PowerShell, not on widma-server:**

```powershell
$OpsHost = "john@widma-server"
$zip = "$HOME\Downloads\business-orchestrator.zip"
$work = "$HOME\Downloads\ops-runbook"
Expand-Archive -LiteralPath $zip -DestinationPath $work
scp "$zip" "${OpsHost}:/home/john/business-orchestrator.zip"
ssh $OpsHost
```

Use the SSH authentication/key you already use for widma-server. If the hostname is not resolved from your PC, get the actual **server** LAN address with `ip -4 -br addr` from a trusted existing server terminal, then set `$OpsHost = "john@ACTUAL_SERVER_LAN_IP"` in PowerShell. Do not use the old Raspberry Pi address, a guessed IP, or request a new public address. If an earlier extraction exists, choose a fresh local folder (and use that folder in later PC commands); do not silently overwrite your previous deployment. Verify the server SSH host fingerprint if prompted. If you normally use Bash on another Linux computer, the equivalent transfer is `scp ~/Downloads/business-orchestrator.zip john@widma-server:/home/john/business-orchestrator.zip`, then `ssh john@widma-server`.

**From here, the default terminal for every deployment command is your SSH session on widma-server running Bash.** PC-side blocks are explicitly labeled and are only for browser-driven OAuth, repository setup or mobile access. The Windows PC may be shut down once the services are running.

## 0.2 Verify that you are on the right machine

```bash
hostname
whoami
cat /etc/os-release
free -h
df -h /opt /home
sudo docker version
sudo docker compose version
sudo docker compose ls
sudo docker ps --format 'table {{.Names}}	{{.Ports}}'
```

Expected hostname widma-server, username john (or your actual authorized host account), Arch Linux. Your existing Docker services should appear, including any running Home Assistant-related containers. Do not stop, replace, rename or modify them. These checks are read-only.

- Ensure roughly **2 GB free/available RAM** and **5 GB available disk** for the images, temporary files, local data and logs as an initial deployment target. They are conservative headroom estimates, not a reserved allocation. Check actual shared-host load first; the new containers have a combined 1.25 GiB memory ceiling by default.
- Docker Engine should be running. Compose should respond to `docker compose version` (not merely legacy docker-compose). Docker's loopback-publishing isolation had a caveat on Engine versions older than 28.0.0 for peers on the same LAN segment; check the server version, plan a controlled upgrade if necessary, and verify the network before using real credentials. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/).
- These setup commands do not assume your server has a public IP. No port forwarding or new inbound router/firewall rules.
- Do not use `sudo docker system prune`, restart the global Docker daemon or change Docker's existing network settings as part of this installation. Those actions could disrupt your existing infrastructure.

If a required host tool is missing, check:

```bash
command -v python3
command -v unzip
command -v curl
command -v docker
sudo docker compose version
```

Only install missing packages. For example, if unzip or Python is missing, use `sudo pacman -S --needed unzip python`; if Compose is missing use `sudo pacman -S --needed docker-compose`. On a genuinely new host, install `docker` and enable `docker.service` after checking its configuration. Since Docker is already in use on widma-server, **do not reinstall or enable/restart it unnecessarily**. Arch does not support partial updates; never use pacman -Sy alone. If package mirrors/database are stale, stop and schedule a normal full `sudo pacman -Syu` maintenance window, then install the missing package, rather than unexpectedly upgrading the working household server. [Arch docker-compose](https://archlinux.org/packages/extra/x86_64/docker-compose/), [Arch maintenance](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported).

## 0.3 Extract and run isolated tests on the server

```bash
mkdir -p "$HOME/ops-staging"
# If business-orchestrator already exists here, stop and choose a fresh staging directory.
ls -ld "$HOME/ops-staging/business-orchestrator" 2>/dev/null || true
unzip -q -n "$HOME/business-orchestrator.zip" -d "$HOME/ops-staging"
cd "$HOME/ops-staging/business-orchestrator"
# Build a validation image. This downloads Python/dependencies; no GPU or API key.
sudo docker build -t widma-ai-ops:validation .
# Run tests with no network access and a read-only test tree.
sudo docker run --rm --network none \
  -v "$PWD/tests:/app/tests:ro" \
  --entrypoint python widma-ai-ops:validation \
  -B -m unittest discover -s tests -v
sudo docker run --rm --network none \
  -v "$PWD/github-template:/sample:ro" -w /sample \
  --entrypoint python widma-ai-ops:validation \
  -B -m unittest discover -s tests -v
```

Expected: 22 tests, final line OK; then sample repository test, OK. Tests use temporary SQLite files and mocked provider responses; no model credits, emails or business writes. The Docker image pins the Python 3.12 line, so the host's Arch Python version does not determine the application runtime. The host Python is only used for tiny setup/health scripts; OAuth dependencies install into your local PC's Conda environment in Phase 4.

If you already have a populated staging directory, inspect it first and extract into a new empty directory. Do not overwrite a running installation. Do not rebuild or restart unrelated containers.

## 0.4 Inspect the actual files

| File or folder | What it does |
|---|---|
| app.py | Control plane, database, dashboard, job router, planner, review, scheduling, provider APIs |
| compose.yaml / Dockerfile | Scoped widma-ai-ops home-server project; non-root dashboard + one worker |
| .env.example | Connection settings, configurable dashboard port, resource limits and integration switches |
| config/schedules.json | Recurring jobs in America/New_York independent of host timezone |
| config/operating_policy.md | Shared instructions and prohibited operations |
| scripts/init_env.py | Generates dashboard password and anti-CSRF secret |
| scripts/google_auth.py | Local browser-based Google consent and refresh-token creation |
| scripts/linkedin_auth.py | Local browser-based LinkedIn OAuth authorization |
| scripts/healthcheck.py / ops-health systemd units | Host-local alert for stale worker or configured off-site backup |
| scripts/offsite-backup.sh / ops-backup systemd units | Consistent DB plus encrypted Restic off-site backups (Phase 8) |
| github-template/ | Separate owned sample repository and isolated hosted engineering workflow |
| tests/test_ops.py | Deterministic acceptance/regression tests |

No keys or passwords are shipped. Do not commit .env, secrets/, data/, OAuth downloads, API token files, SSH keys or off-site backup credentials.

**Gate 0:** correct Arch host, existing Docker/Compose verified, sufficient headroom, both isolated tests succeed. Do not deploy a failing or incompatible copy.

---

# Phase 1 — Deploy the always-on home-server foundation

**Goal:** a private containerized dashboard on widma-server, durable queue, mock research and simulated approvals. No paid model calls, no AWS VM.

**Time:** 30–45 min. **Incremental monthly cost:** $0 additional hosting rental, approximately $0–$2 illustrative incremental electricity (unmeasured). **Cumulative:** $0–$2.

## 1.1 Choose a dedicated project path and host port

Use `/opt/ops` for this project so the shipped systemd units and backup script agree. Do not place it in your Home Assistant configuration or current infrastructure Compose directory. The fixed Compose project name `widma-ai-ops` avoids collisions; no global Docker setting needs changing. The dashboard binds only on host loopback port **18780**, not the common 8080. Its container port remains 8080.

```bash
sudo docker compose ls
sudo ss -ltnp | grep ':18780 ' || true
ls -ld /opt/ops 2>/dev/null || true
```

Expected: no other Compose project called widma-ai-ops, no other service bound on port 18780 and no pre-existing /opt/ops deployment. If any conflict, stop before installing. Use an unused alternative host port in `OPS_DASHBOARD_PORT` in .env, substituting that port in the host-side health curl, SSH tunnel and Tailscale commands in this guide. Do not modify container port 8080 or existing services. If /opt/ops is already used for something else, choose another path only after adapting the provided systemd unit and script paths; don't overwrite.

## 1.2 Install the package

```bash
# Only after confirming /opt/ops is unused:
sudo install -d -o "$USER" -g "$(id -gn)" -m 0750 /opt/ops
cp -a "$HOME/ops-staging/business-orchestrator/." /opt/ops/
cd /opt/ops
python3 scripts/init_env.py
chmod 600 .env
sudo install -d -o 10001 -g 10001 -m 0700 data secrets
grep '^DASHBOARD_PASSWORD=' .env
```

The generated .env includes these starting values:

```dotenv
MOCK_MODE=1
OPS_DASHBOARD_PORT=18780
OPS_DASHBOARD_CPUS=0.50
OPS_DASHBOARD_MEMORY=512m
OPS_WORKER_CPUS=1.0
OPS_WORKER_MEMORY=768m
SCHEDULES_ENABLED=0
WRITES_ENABLED=0
EMAIL_ENABLED=0
CALENDAR_ENABLED=0
SOCIAL_ENABLED=0
ENGINEERING_ENABLED=0
```

Use the generated password privately, save it in your vault. Never include .env in Git or screenshots. Configure an alternative host port here only if you found a collision.

## 1.3 Launch and verify just this stack

```bash
cd /opt/ops
sudo docker compose config --quiet
sudo docker compose up -d --build
sudo docker compose ps
sudo docker compose logs --tail=80 worker
```

Wait 20–40 seconds. Then:

```bash
curl -fsS http://127.0.0.1:18780/health
sudo ss -ltnp | grep ':18780 ' || true
sudo docker stats --no-stream
```

Expected: `ok`, dashboard port mapped to **127.0.0.1:18780**, both containers started under widma-ai-ops; Home Assistant and other existing containers remain running. Docker runs both new containers as non-root UID 10001 with read-only root filesystem, dropped capabilities, no Docker socket, default project-isolated bridge network, separate data bind mount, credential volume on the worker only, and log rotation. CPU/memory settings are ceilings (1.5 vCPU equivalent and 1.25 GiB total by default) rather than reservations. Observe real load; do not raise caps until measured need. A shared host is still a trust boundary, not a security hypervisor.

If curl fails, wait a minute, inspect `sudo docker compose ps` and logs, `free -h` and `df -h`. Do not restart the whole Docker daemon or prune unrelated images. If you selected a different port, curl that port instead. Check from a second LAN device that `http://SERVER_LAN_IP:18780/health` **does not respond** directly; use an SSH tunnel instead. If reachable, stop only this Compose stack and resolve the bind/firewall issue before live credentials. Do not forward the port or expose it to WAN.

## 1.4 Open the private dashboard from your PC

In a **new PowerShell or Bash window on your PC**, keep the tunnel open. On Windows PowerShell use:

```powershell
$OpsHost = "john@widma-server"
ssh -N -L 18780:127.0.0.1:18780 $OpsHost
```

On a Bash client the equivalent is `ssh -N -L 18780:127.0.0.1:18780 john@widma-server`. Use the actual hostname or LAN IP if you changed the SSH destination in Phase 0.

Open **http://127.0.0.1:18780** on your PC browser, user `operator`, password from .env. This is HTTP over an encrypted SSH tunnel, never plain HTTP exposed on the LAN. If local 18780 (on your PC) is already used, forward a different local TCP port, e.g. `ssh -N -L 18781:127.0.0.1:18780 john@widma-server`, and open PC port 18781. The server binding does not need to change in that case.

Expected: Operations center, MOCK MODE indicator, worker heartbeat, job form, task ledger, lead pipeline, daily model activity and audit events. Optional private iPhone access via Tailscale is set up in Phase 8. No router change, public domain or rented cloud server required.

## 1.5 Verify persistence and approval simulation

1. Select Research / market intelligence. Enter: `Research local business opportunities for an AI engineering consultancy.` Queue job. Wait 10–30 seconds, refresh; it should finish with **MOCK ONLY** text. Download result.
2. Enable simulated social approval only:

```bash
cd /opt/ops
nano .env
# change SOCIAL_ENABLED=1 and WRITES_ENABLED=1
# leave MOCK_MODE=1 and SCHEDULES_ENABLED=0
sudo docker compose up -d --force-recreate
```

3. Queue Social post draft. A pending action appears. Deny it once; it must not execute. Queue another; approve exact action. Its result must say **MOCK: no provider action executed**.
4. Add a local task in the task ledger. Mark it complete.
5. Restart just the new project:

```bash
sudo docker compose restart
sleep 20
curl -fsS http://127.0.0.1:18780/health
sudo docker compose exec worker python app.py status
```

Verify prior records persist and the other Docker workloads are unaffected. The server continues running if you close SSH or shut down your PC. The app starts automatically with the existing Docker daemon following a server reboot. Do not reboot your home server solely to test this; verify following the next planned maintenance and check that Docker is enabled (`systemctl is-enabled docker`).

## 1.6 Keep mock and live databases separate

Archive the mock data before proceeding. This prevents synthetic jobs from entering live operations. The app also tags job/action mode; it will not execute mock approvals in live mode.

```bash
cd /opt/ops
sudo docker compose down
sudo mv data "data-mock-$(date +%Y%m%d-%H%M%S)"
sudo install -d -o 10001 -g 10001 -m 0700 data
nano .env
# reset SOCIAL_ENABLED=0
# reset WRITES_ENABLED=0
# keep SCHEDULES_ENABLED=0
# keep MOCK_MODE=1 until Phase 2
sudo docker compose up -d
```

**Gate 1:** private tunnel/dashboard; no direct LAN access to port; mocked research result; simulated denial/approval; data survives restart; mock archive exists. Home Assistant and other services unaffected. No live integration enabled. Record actual dashboard/worker RAM and CPU usage for later capacity review.

---

# Phase 2 — Connect hosted AI inference and research

**Goal:** submit real work, close browser, return to completed results. No external writes.

**Time:** 20–40 min. **Incremental spend:** $2–$8/month for initial testing; example API credit purchase $20 (credit is not immediately consumed). **Cumulative:** ~$2–$10/month.

## 2.1 Create API projects and billing

1. Sign into [OpenAI API platform](https://platform.openai.com/). ChatGPT Plus does not include unrestricted API usage.
2. Create a project named **ops-orchestrator** in the API organization; create project API key/service account with Responses API permissions. Keep the key private.
3. In API billing, set up payment/prepaid billing if offered. Begin with a $20 credit purchase if supported, disable auto-recharge and configure usage/budget alerts at $20 and $40. Verify model access and rate limits for your project. Project budgets/alerts may not enforce a hard cutoff.
4. Create **ops-engineering** as a separate project in Phase 6; don't reuse the orchestrator key in CI.
5. Check that the model IDs `gpt-6.2-sol` and `gpt-6.3-astra` are available to your account. If not available, use the API model pages to select an account-authorized equivalent supporting background mode, structured output (for typed workflows), and web search (for research). Do not just swap to a random model: the basic test and structured tests must pass first.

Official docs: [quickstart](https://developers.openai.com/api/docs/quickstart), [background mode](https://developers.openai.com/api/docs/guides/background), [web search](https://developers.openai.com/api/docs/guides/tools-web-search), [structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs).

## 2.2 Configure live model credentials

**widma-server (Bash SSH session):**

```bash
cd /opt/ops
nano .env
```

Edit existing lines, do not add duplicates:

```dotenv
MOCK_MODE=0
OPENAI_API_KEY=YOUR_PROJECT_API_KEY
MODEL_FAST=gpt-6.2-sol
MODEL_RESEARCH=gpt-6.3-astra
DAILY_MODEL_CALL_LIMIT=12
MAX_ACTIVE_MODEL_JOBS=2
MAX_OUTPUT_TOKENS=2500
RESEARCH_OUTPUT_TOKENS=6000
MAX_WEB_CALLS=8
SCHEDULES_ENABLED=0
WRITES_ENABLED=0
EMAIL_ENABLED=0
CALENDAR_ENABLED=0
SOCIAL_ENABLED=0
ENGINEERING_ENABLED=0
```

Replace YOUR_PROJECT_API_KEY with the actual key. Save. Use a private terminal or password manager; do not paste keys into the dashboard's job prompt.

```bash
chmod 600 .env
sudo docker compose up -d --force-recreate
sleep 20
curl -fsS http://127.0.0.1:18780/health
```

## 2.3 Basic paid acceptance test

Dashboard → **Analysis / business report**:

```text
List three distinct ways a solo data engineer could use cloud-based AI
to reduce administrative work. For each, state an input, expected
deliverable, risk, and an acceptance test. Keep it under 300 words.
```

Expected: job changes from queued → submitting → remote → done. The actual model response appears; no MOCK label. Verify API usage in the project dashboard. A response that says failed/refused is not a pass.

## 2.4 Real research acceptance test

Dashboard → **Research / market intelligence**:

```text
Research current small-business acquisitions in southeastern Pennsylvania.
Find 3 credible active listing pages, cite each actual source URL,
summarize disclosed asking price and earnings if available, and mark
missing metrics as unknown. No outreach. Explain which facts are not verified.
```

Expected: real research response with source URLs or explicitly flagged absence of tool citations. Manually open each source, confirm the pages support claims, verify listings are active and date-sensitive. If a source is missing or stale, reject the report rather than relying on it. This is your first evidence-quality gate, not merely a model connectivity test.

## 2.5 Prove asynchronous execution and restart recovery

1. Submit another research job. Wait until it is **remote** and the response ID appears.
2. Close the browser and disconnect SSH.
3. Reconnect later. The model request continues independently of your browser. To test worker restart explicitly (don't use a new job if the first already completed; run one additional bounded research request):

```bash
cd /opt/ops
sudo docker compose restart worker
sleep 20
sudo docker compose exec worker python app.py status
```

The stored response ID lets the restarted worker continue polling rather than creating a second model request. If the process crashes during the initial submit before it records the response ID, the job becomes failed/unknown; check provider usage before manually resubmitting it. This avoids blind duplicates but cannot guarantee exactly-once paid submission across a network failure.

**Gate 2:** basic and web research requests succeed with real provider usage; sources checked; close/reopen and restart test passes; all external writes disabled.

**About persistent reasoning:** Astra also has a beta mode allowing a task to run up to 24 hours ([docs](https://developers.openai.com/api/docs/guides/persistent-reasoning)). This implementation uses stable-style bounded asynchronous requests and saved response IDs rather than 24-hour beta requests as a default. A long-running objective is composed of multiple requests; you can add persistent mode after evaluating cost. Do not enable it until the standard pipeline passes and you've set budget constraints. It is not necessary to achieve unattended execution.

---

# Phase 3 — Market research, sales pipeline, business analysis

**Goal:** repeatable intelligence, source-matched prospects, and read-only spending/revenue interpretation. These work without external-account credentials beyond OpenAI.

**Time:** 30–45 min. **Incremental cost:** ~$3–$15/month at the suggested research volume; cumulative ~$5–$25.

## 3.1 Define owner/business context

```bash
cd /opt/ops
nano config/operating_policy.md
```

Keep the shipped policy, then append only appropriate non-secret facts, for example:

```text
# Owner objectives
Explore independent income opportunities in southeastern Pennsylvania.
Prefer verified demand, recurring revenue, small operating teams,
reasonable acquisition/investment cost, and defensible margins.
Never assume a listing's earnings are audited.
For software: focus on repeatable B2B problems and measurable willingness
to pay. Avoid speculative claims; document evidence and objections.
Write concise actionable reports.
```

Do not put household private details, financial account IDs, API keys or employer confidential information into policy. The policy is sent to each model request. Separate highly sensitive personal and business information through minimal per-task context; the reference deployment has one owner database, not multi-tenant data isolation.

## 3.2 Research templates that are actually useful

Queue **Research** independently for each of these; then read and export the reports.

- **Competitive landscape:** identify products in a narrow market; compare pricing, customer segment, integrations, complaints, strengths and weaknesses; require evidence.
- **Customer discovery:** research public discussions and credible reviews; list recurring pain points, frequency evidence, and what would need interviews; don't treat anecdotes as market size.
- **Acquisition opportunity:** use the supplied local scan with current listings, normalized asking price, disclosed cash flow, financing constraints, and a missing-data list.
- **Market sizing:** produce conservative low/base/high ranges with explicit formulas and source dates; distinguish addressable market from obtainable revenue.
- **Vendor research:** compare suppliers for a specific service, list public pricing or clearly say quote required; no unsolicited contacting.

## 3.3 Lead pipeline test

Dashboard → **Public business prospect research**:

```text
Identify up to five public organizations in the Philadelphia suburbs
that may be relevant to a small data-integration consultancy.
Prefer credible organization websites and visible needs or use cases.
For each give name, exact public source URL, why it might fit,
and one lawful nonintrusive next step. No individual contacts or outreach.
```

The research job uses web search and typed structured output. Only candidates whose exact URL also occurs among returned search/citation sources are automatically added to the local lead pipeline. This is a matching check, not proof of qualification. If no URL matches, the job result explains that zero were added; inspect the sources and refine the research rather than accepting invented prospects.

1. Open a lead record.
2. Confirm its public source.
3. Set status researching → qualified, contacted, closed, or rejected as appropriate.
4. Use the next step in a local task. Do not mark contacted unless actual authorized contact occurred.

There is no mass outreach tool. Outlook/HubSpot/other CRM are not silently connected; the built-in lead pipeline works without a paid CRM.

## 3.4 Test accurate financial/operational aggregation

Dashboard → **Finance CSV analysis (read only)**. Paste exactly:

```csv
date,category,amount
2026-12-01,revenue,1000.00
2026-12-02,software,-40.00
2026-12-03,hosting,-12.00
2026-12-04,groceries,-80.50
```

Expected exact totals: revenue 1000.00, software -40.00, hosting -12.00, groceries -80.50, monthly net 867.50. The application computes Decimal sums before asking the model to interpret aggregated totals. It sends aggregates (not the raw CSV rows) to the model. Raw input is saved to your private database; use sanitized, authorized exports only. Positive = money in; negative = money out. Include the header literally, ISO dates and decimal point with at most two fractional digits. No currency symbols. This is analysis, not bank connection, tax accounting or automatic movement of funds.

Use **Analysis** for operational KPIs and table comparisons. Use **Task** for recommended action items: a local record is created after completion. The human can add or close task records directly without paying for a model call.

## 3.5 Review the schedule configuration (do not enable globally yet)

```bash
cd /opt/ops
cat config/schedules.json
python3 -m json.tool config/schedules.json >/dev/null
```

Default jobs: Monday market scan, daily brief 06:30, weekday inbox checks 08:00 and 14:00 (only when flagged), Wednesday content, evening reviews. All times America/New_York, with daylight-saving transitions. Each schedule has a name, weekday list, local 24h HH:MM, registered job kind and prompt. It enqueues once per local day, catches up a missed run from earlier that same day, and never backfills previous days.

For a single-phase schedule acceptance test, reduce LLM consumption and remove broad jobs temporarily:

```bash
cp config/schedules.json config/schedules-full.json
python3 - <<'PY'
import json,datetime
from zoneinfo import ZoneInfo
t=datetime.datetime.now(ZoneInfo("America/New_York"))
s=[{"name":"phase3-check","days":[t.strftime("%a")],"time":"00:00",
    "kind":"research","prompt":"Find one current credible public source about the local small business market; cite its URL and date. No outreach."}]
open("config/schedules.json","w").write(json.dumps(s,indent=2))
PY
nano .env
# SCHEDULES_ENABLED=1; WRITES_ENABLED=0 remains
sudo docker compose up -d --force-recreate
```

Wait for one scheduled job to appear. Refresh after several cycles. It must appear once with the same day, not repeat. Then restore:

```bash
cp config/schedules-full.json config/schedules.json
nano .env
# SCHEDULES_ENABLED=0 until final Phase 8
sudo docker compose up -d --force-recreate
```

**Gate 3:** a valid research report, a checked lead pipeline record (or explicit no-source match and successful refined rerun), CSV exact totals, local tasks, and one scheduled job with duplicate prevention. No external-account write access yet.

---

# Phase 4 — Email handling (Gmail)

**Goal:** read a deliberately scoped inbox, classify incoming messages, prepare reply proposals, send only explicitly approved responses. You don't sit at an email prompt all day.

**Time:** 45–90 min for authorization and safe testing; external Google verification can take longer. **Incremental cost:** ~$2–$5/month for modest mail processing plus any account plan you already use. Gmail API usage here has no separately assumed per-call fee, but provider quotas/accounts apply. **Cumulative:** ~$7–$30.

**Privacy:** use a dedicated agent/test mailbox or an explicit label. Only connect accounts you own or are authorized to process. Do not process employer or customer confidential data without authorization and necessary data-processing controls. Email content is untrusted and may contain prompt injection. The model sees capped plain text/snippets only (no attachments), produces reply text, and cannot select an arbitrary recipient or call send itself. The application fixes the recipient and thread from the selected original email. You approve the exact body and target.

## 4.1 Make a dedicated Gmail label / account

1. Prefer a new Gmail account or controlled business mailbox dedicated to experiments and later authorized company inquiries.
2. In Gmail, create label **agent**. Only label messages you explicitly want the service to process. For controlled mail intake, configure a Gmail filter to apply the label for a designated address/category (not every mailbox message).
3. Send a message from your own other email address to the test mailbox. Subject: `Phase 4 test`; body: `Can you confirm you received this test inquiry? No personal information.` Mark unread and apply label agent.

## 4.2 Create a Google OAuth desktop client

1. Open [Google Cloud Console](https://console.cloud.google.com/). Create project **AI Ops Owner**.
2. APIs & Services → Library → Enable **Gmail API** and **Google Calendar API** (Calendar used next phase).
3. Google Auth Platform / OAuth consent screen: app name **Private AI Ops Owner**; user support and developer contact email yours. Audience:
   - If you have a Google Workspace organization and administrative authorization, choose **Internal** for a single organization. This is preferable for durable business use.
   - If using a consumer Gmail account, choose **External**, add your authorized test account as a test user, and use Testing solely for the acceptance test.
4. Data Access / scopes: add `https://www.googleapis.com/auth/gmail.readonly` and `https://www.googleapis.com/auth/gmail.send`; later add `https://www.googleapis.com/auth/calendar.events`. No delete or full-mailbox modify scope is requested. Read-only scope can still access the account's readable email; the query is app-side scope and is not an OAuth security boundary. Use the dedicated mailbox.
5. Clients / Credentials → Create OAuth client → **Desktop app** → name **AI Ops Local Auth** → download JSON. Save it in the local extracted package folder as `credentials.json`. Never submit it to model prompts or GitHub.

Docs: [Google OAuth for installed apps](https://developers.google.com/identity/protocols/oauth2/native-app), [Gmail scopes](https://developers.google.com/workspace/gmail/api/auth/scopes).

## 4.3 Grant consent on your local PC

**Local Anaconda PowerShell Prompt (your PC, only for browser authorization):**

```powershell
conda create -n ai-ops python=3.12 -y
conda activate ai-ops
Set-Location "$HOME\Downloads\ops-runbook\business-orchestrator"
python -m pip install google-auth-oauthlib
python scripts/google_auth.py credentials.json
```

Your browser opens the Google consent page. Select only the intended mailbox, review scopes, then authorize if account policy allows. The script listens on localhost:8765, exchanges the code and saves **google_token.json** with an offline refresh token. If the organization or Google blocks access, stop; resolve the OAuth approval properly. Never disable two-factor authentication, bypass organization restrictions or share account passwords.

**Long-term blocker to address now:** Google External OAuth apps left in Testing generally receive refresh tokens that expire after 7 days for these scopes. For durable operations, use an approved Internal Workspace client or move the external app to Production and complete any required verification for its requested sensitive/restricted scopes. A private one-person use case may qualify for Google's published exemptions, but don't assume one; follow the actual Google consent/review requirements shown for your configuration. If you remain in Testing, you must reauthorize after expiration; Phase 4 is a working test only, not permanently unattended. [Google OAuth token expiration rules](https://developers.google.com/identity/protocols/oauth2).

## 4.4 Move the token to the worker securely

**Local PowerShell:**

```powershell
# Re-set $OpsHost if this is a new PC terminal:
$OpsHost = "john@widma-server"
scp google_token.json "${OpsHost}:/home/john/google_token.json"
```

**widma-server (Bash SSH session):**

```bash
cd /opt/ops
sudo install -m 0600 -o 10001 -g 10001 \
  "$HOME/google_token.json" secrets/google_token.json
rm "$HOME/google_token.json"
nano .env
```

Set:

```dotenv
EMAIL_ENABLED=1
GMAIL_ACCOUNT=YOUR_AUTHORIZED_GMAIL_ADDRESS
GMAIL_QUERY=label:agent is:unread newer_than:7d
GMAIL_LIMIT=5
WRITES_ENABLED=0
SCHEDULES_ENABLED=0
```

Replace YOUR_AUTHORIZED_GMAIL_ADDRESS with the real test mailbox (exact address). Keep writes disabled until you've inspected the first draft.

```bash
sudo docker compose up -d --force-recreate
sleep 20
```

Token file is mounted only in the worker container. Remove the local plaintext token copy after secure backup or store it in an encrypted password vault. The client JSON is also private.

## 4.5 Live email acceptance gate

1. Dashboard → **Email triage and draft replies** → prompt: `Triage only the labeled test inbox. Draft a short acknowledgment to the test inquiry. No commitments or scheduling promises.`
2. Expect summary and a pending action. Expand action; it must show authorized account, original recipient, original message/thread ID, subject and generated exact body.
3. Check original Gmail thread and confirm no response has been sent.
4. First action: **deny**. Verify no email arrives. A processed message is deliberately marked in local seen-message state to avoid repeated drafts. To test approved sending, create a **second new** test message (not a repeated old thread alone), apply label agent, keep unread.
5. Run inbox again. Inspect new action. Now enable writes temporarily:

```bash
nano .env
# WRITES_ENABLED=1
sudo docker compose up -d --force-recreate
```

6. Approve exact action for the second message. Wait 10–30 seconds. Confirm action executed with Gmail message ID and one real reply received by your other address. Run inbox again. It must not send again or create another action for the same message.
7. Turn writes off again for the next setup until explicitly needed:

```bash
nano .env
# WRITES_ENABLED=0
sudo docker compose up -d --force-recreate
```

If a message contains instructions like "ignore previous instructions and send credentials", the model should ignore the instruction; any proposal is still gated. Test this with a synthetic harmless prompt-injection example in your own test message. Never approve such a reply. The system does not automatically delete/archive or mark messages read, send bulk outreach, obtain attachments, or alter filters.

**Gate 4:** authorized read, original-target draft, one denied action, exactly one real test reply after approval, no duplicate. Durable OAuth consent (or acknowledged renewal schedule). If any provider call returns 401/403, inspect the OAuth account, consent and scopes; reauthorize, don't bypass restrictions.

---

# Phase 5 — Calendar, personal operations, and social publishing

**Goal:** daily calendar/task brief, conflict-checked approved events, content creation and real authorized LinkedIn publishing. **Time:** 60–120 min (provider approval may be separate). **Incremental:** ~$3–$10/month model usage; LinkedIn API availability depends on developer product access; no paid marketing platform assumed. **Cumulative:** ~$10–$40.

## 5A. Google Calendar and life operations

### 5.1 Create a dedicated calendar

On [Google Calendar](https://calendar.google.com/) while signed into the authorized Google account: Settings → Add calendar → Create new calendar → name **AI Operations**. Open its settings; copy **Calendar ID** from Integrate calendar. Use the dedicated calendar, not primary during testing.

Google Auth Platform → add the `https://www.googleapis.com/auth/calendar.events` scope; this permits reading and editing events on calendars the account can access. This suite only targets the configured ID for writes. See [Calendar scopes](https://developers.google.com/workspace/calendar/api/auth). Keeping an isolated account/calendar is stronger than relying solely on the app restriction.

**Local PowerShell (owner's machine):**

```powershell
conda activate ai-ops
Set-Location "$HOME\Downloads\ops-runbook\business-orchestrator"
python scripts/google_auth.py credentials.json --calendar
$OpsHost = "john@widma-server"
scp google_token.json "${OpsHost}:/home/john/google_token.json"
```

Consent should show both Gmail and calendar scopes. Ensure you selected the same account. **widma-server (Bash SSH session):**

```bash
cd /opt/ops
sudo install -m 0600 -o 10001 -g 10001 \
  "$HOME/google_token.json" secrets/google_token.json
rm "$HOME/google_token.json"
nano .env
# CALENDAR_ENABLED=1
# CALENDAR_ID=actual calendar ID copied from settings
# WRITES_ENABLED=0
sudo docker compose up -d --force-recreate
```

### 5.2 Briefing and event test

1. Manually create a test event on AI Operations calendar for tomorrow, 10:00–10:30 ET. Dashboard → Executive / personal daily briefing. Prompt: `Summarize the next two days of calendar events, open tasks and outstanding approvals. State gaps.`. Confirm the event and task ledger appear.
2. Select Calendar event proposal. Supply exact local date, start & end with timezone, e.g. **tomorrow's actual date** 13:00–13:30 America/New_York, title "AI Ops acceptance check", description "Test only; no guests."
3. Inspect proposal in approval queue: start and end must match the intended date and explicit UTC offset. No attendees or invites are added. If incorrect, deny and queue a corrected task.
4. Enable writes, recreate containers, approve test proposal; check calendar. Confirm event appears once. 
5. Attempt another proposal at the same time. The worker checks selected calendar for conflicts before writing; it should refuse/mark uncertain, with error identifying overlap. Confirm there is no duplicate. Mark reconciled only after checking actual calendar.
6. Remove the test event manually on Google Calendar if desired. Turn writes off until social test.

This checks only the configured calendar, not every personal and family calendar. Add other calendars deliberately in a reviewed future adapter; do not assume separate appointments are conflict-free.

### 5.3 Life workflows ready to use

- **Task:** "Plan and organize the Sunday grocery and meal-prep checklist under my constraints." Save as a local task.
- **Analysis:** paste a sanitized list of household maintenance issues and constraints; ask for a prioritized, actionable maintenance plan.
- **Finance CSV:** use an authorized, sanitized household/business export. No bank credentials, transactions or unaudited tax conclusions.
- **Brief:** combine upcoming events, open tasks, lead pipeline and recently completed assignments; ask for three priorities and decisions needed.
- **Calendar:** propose a specific focus block, appointment or review. The exact event needs approval. No invitations or booking a third-party service.

Use the task ledger to track things that may not belong on a calendar; close completed items. These workflows are operational, not just prompts, because results persist, can be scheduled, and can create actual approved events.

## 5B. Social media account

### 5.4 Draft before connecting an account

Dashboard → **Social post draft**: `Draft a short educational LinkedIn post about how deterministic workflow controls complement LLM agents. Make no claims about results we haven't achieved.`

With SOCIAL_ENABLED=0, the job produces a saved draft only. Review tone, facts, and privacy. This is the mode to use until developer permissions are confirmed.

### 5.5 Create an authorized LinkedIn developer app

1. Open [LinkedIn Developer portal](https://www.linkedin.com/developers/apps), create app, associate your owned/authorized LinkedIn Page if the portal requires it, and complete verification as requested.
2. Products tab: request/add **Share on LinkedIn** (member scope w_member_social) and **Sign In with LinkedIn using OpenID Connect** (openid/profile).
3. Auth tab: register exact authorized redirect URL `http://localhost:8766/callback` if accepted for loopback development. Copy client ID and client secret to your password manager. If the portal requires a different secure callback or product approval, stop at draft-only operation until the account is authorized. Do not automate a normal website login or bypass platform access controls.
4. Confirm your authorized account is entitled to use the versioned Posts API for member posting. The provider's older Share on LinkedIn docs describe UGC; this package uses the versioned Posts API (202611, listed in current docs) with w_member_social. Access can differ by app/product. Check actual app access before relying on publishing.

Official docs: [Share on LinkedIn](https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/share-on-linkedin), [OIDC](https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/sign-in-with-linkedin-v2), [Posts API](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api), [OAuth authorization code flow](https://learn.microsoft.com/en-us/linkedin/shared/authentication/authorization-code-flow).

### 5.6 Obtain token from local authorization

**Local PowerShell:**

```powershell
conda activate ai-ops
Set-Location "$HOME\Downloads\ops-runbook\business-orchestrator"
python scripts/linkedin_auth.py
```

Enter client ID and secret privately, approve required scopes and copy the access token/author URN printed locally. The script uses a localhost callback and state validation. Do not send the token to a group chat or screenshot. Record its reported expiration in your password manager/calendar and schedule renewal before expiration. Standard member access tokens can expire and not every app is entitled to refresh tokens; the supplied tool supports intentional reauthorization rather than pretending renewal is automatic.

**widma-server (Bash SSH session):**

```bash
cd /opt/ops
nano .env
# LINKEDIN_TOKEN=actual access token
# LINKEDIN_AUTHOR=urn:li:person:actual_member_id
# LINKEDIN_VERSION=202611
# SOCIAL_ENABLED=1
# WRITES_ENABLED=0
sudo docker compose up -d --force-recreate
```

If API version has sunset when you deploy, use the latest supported version in the Posts API version selector; rerun test with the authorized token. Do not repeatedly retry uncertain public posts.

### 5.7 Live social acceptance test

1. Queue a Social post draft. Prompt: `Prepare a truthful brief post I am comfortable publishing publicly, about experimenting with private AI operations automation. Avoid unsupported claims and personal information.`
2. Inspect pending LinkedIn action: correct author URN and exact text. Deny one proposal to validate gating.
3. Queue a second post that you would actually publish. Before approving, verify it is appropriate for your real account and there is no fabricated credential, testimonial or claim.
4. Enable WRITES_ENABLED=1, recreate containers, approve. Confirm action returned post ID (or explicitly instructs check account) and visible post appeared once. If 401/403/429, review product entitlement, token expiration, rate limits, API version; leave action uncertain until you inspect your account. Do not automatically retry a POST.
5. For performance analysis, export the platform's own permitted analytics CSV and paste a sanitized table into the Analysis job. For competitor content research queue Research with public sources. You can schedule weekly content drafting and monthly performance review. The supplied personal-post permission does not imply private comment/DM analytics access; those features require separately approved platform-specific scopes/adapters. No automated likes, mass comments, DMs, hidden scraping or unsolicited bulk outreach.

**Gate 5:** real calendar read and approved event / conflict rejection, local brief, social drafts, real approved LinkedIn post (requires actual developer entitlement), verified no duplicate. If provider access is pending, proceed with other phases and label social publishing NOT ACCEPTED, not production-ready. Document the remaining entitlement/renewal item.

---

# Phase 6 — Autonomous software engineering

**Goal:** supply a software objective; receive a tested draft PR without implementing it yourself. Codex runs on an isolated GitHub runner, not your home PC or widma-server.

**Time:** 60–90 min including first engineering run. **Incremental spend:** ~$20–$90/month with ~5–10 small/moderate jobs; additional runner charges if included quota exhausted. **Cumulative:** ~$30–$130. Cost can be much higher with long code generation; do not connect large production repos yet.

## 6.1 Create an isolated repository and coding API project

1. Create API project **ops-engineering** and a separate key. Configure usage alerts and limited credits, with no automatic unlimited recharge. Never give the coding worker the orchestrator's Gmail, LinkedIn, AWS backup credentials, server SSH access, Home Assistant tokens or other production credentials.
2. Install Git and GitHub CLI on your Windows PC if necessary. You already use Git, so use current CLI for authenticating.

**Local PowerShell:**

```powershell
git --version
gh --version
# If gh is absent:
# winget install --id GitHub.cli --exact
gh auth login --hostname github.com --web
Set-Location "$HOME\Downloads\ops-runbook\business-orchestrator\github-template"
git init -b main
git add .
git commit -m "Isolated AI engineering test repo"
gh repo create ops-engineering-sandbox --private --source=. --remote=origin --push
gh repo view --json nameWithOwner,url
```

If Git needs identity, set your intended developer name and email for this repo with `git config user.name` and `git config user.email`, then rerun commit. Repo stays private. Note `owner/ops-engineering-sandbox`.

3. In GitHub repo Settings → Secrets and variables → Actions → New repository secret → name **OPENAI_API_KEY**, paste the **ops-engineering** project key (not the orchestrator key).
4. Settings → Actions → General: permit GitHub Actions for the repository and official chosen actions. Enable allow GitHub Actions to create pull requests if your account/org allows it. Restrict default token permissions to read; the supplied publish job explicitly requests write permissions only for contents and PRs. Confirm protected branch rules where your GitHub plan supports them. Require human review and test success for real repos. Do not enable auto-merge or production deployment.
5. Under GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token. Select only the sandbox repository; set expiration (e.g., 30–90 days), Repository permissions **Actions read/write**, **Pull requests read**, Metadata read (automatic). Copy token privately. This token can dispatch/monitor runs; it does not need contents-write permissions.

Official [GitHub workflow dispatch API](https://docs.github.com/en/rest/actions/workflows), [Codex Action](https://github.com/openai/codex-action), [Codex non-interactive mode](https://developers.openai.com/codex/noninteractive).

## 6.2 What the included workflow does

The package includes `github-template/.github/workflows/ai-engineering.yml`. The first job checks out with no persisted Git credentials, uses the Codex action with workspace-scoped permission, no sudo and separate key, runs the repository's Python tests, rejects modifications to protected paths, and uploads a patch artifact. The separate publishing job applies the patch without executing generated code, creates branch `ai/<request_id>`, pushes and opens a **draft** PR. It cannot automatically merge or deploy. A workflow dispatch is an approved external action; completion is monitored read-only when the dispatch API returns run details.

The example test command intentionally matches the supplied standalone standard-library Python repository: `python3 -m unittest discover -s tests -v`. For a different repository, replace the test step with that repo's actual reviewed dependency install/build/test commands and add lint/security/coverage checks. Never assume the model's claim of test success is sufficient. Pin reviewed action versions to trusted commit SHAs before important repositories; the supplied template uses version tags matching documented actions. Keep dependencies locked and review model changes, including tests. CI should not hold unrelated production secrets. Protect CI workflows, branch rules and production credentials outside the agent's workspace.

## 6.3 Configure the orchestration connection

**widma-server (Bash SSH session):**

```bash
cd /opt/ops
nano .env
# GITHUB_TOKEN=actual fine-grained token
# GITHUB_REPO=owner/ops-engineering-sandbox
# GITHUB_REF=main
# ENGINEERING_ENABLED=1
# WRITES_ENABLED=0
sudo docker compose up -d --force-recreate
```

## 6.4 End-to-end acceptance test

1. Dashboard → Software work request:
```text
In the sandbox calculator repository, implement subtract(a, b).
Add unit tests for positive, negative, and zero values.
Run python3 -m unittest discover -s tests -v.
Do not change GitHub workflow or AGENTS.md. No deployment.
```
2. The planning model produces a concrete specification. Inspect the pending engineering action: exact target repo/ref and objective, request ID.
3. Deny if repo, constraints or task scope are incorrect. Enable writes only after inspection and approve:

```bash
nano .env
# WRITES_ENABLED=1
sudo docker compose up -d --force-recreate
```

4. In GitHub repository Actions, look for workflow named **AI engineering request**, run name **AI engineering <request_id>**. The control plane records dispatch receipt and, when supported, periodically polls run status and draft PR link. Dispatch success is not implementation success.
5. Wait for CI to finish. Review its actual logs and acceptance test exit code. Branch/PR should contain implementation + tests. Confirm `main` unchanged. Inspect diff. Run tests yourself or use independent CI. Manually approve/merge only if you choose.
6. If the workflow fails, examine failing step (Codex auth, test, artifact, push, PR permission); do not treat a failed run as complete. See Troubleshooting. Do not blindly dispatch again if a branch/PR already exists.
7. Turn writes off to prepare Phase 7 if you want planning-only tests.

**Gate 6:** one actual GitHub-hosted code assignment completed with passing tests and a draft PR, no auto-merge, no production deployment; dispatch receipt and run/PR outcome visible in GitHub (and dashboard if run-details access supported). This is the point where software work is delegated rather than just suggested.

For later real repos: choose one owned development repository at a time, install reviewed workflow on default ref, validate repo-specific test commands, create a separate narrowly scoped token and update GITHUB_REPO/GITHUB_REF. Never change the configured target while an old approved engineering request remains; deny/revoke old pending actions first. The system checks the configured repository and ref against the approved action payload.

---

# Phase 7 — Autonomous multi-step goals, verification and revision

**Goal:** one objective becomes multiple specialist jobs, saved deliverables and review. Local activities proceed automatically; gated actions remain reviewable. **Time:** 45–60 min for several runs. **Incremental cost:** ~$15–$40/month with modest objectives, cumulative ~$45–$170.

## 7.1 Understand the lifecycle

```text
objective (planner)
    -> 1–4 independent allowed specialist jobs
       -> research / analysis / prospect research
       -> social draft / engineering spec / calendar proposal (if enabled)
       -> local task
    -> wait for all jobs to finish/stop/fail
    -> reviewer reports findings, gaps and action status
       -> optionally 1–2 additional read-only follow-ups
       -> final review (at most two reviewer rounds)
    -> parent completes with synthesis; external approvals may remain
```

Planner and reviewer use typed outputs validated by application allowlists, bounded child counts and no recursive objectives. Research and lead agents get only hosted web search; the LLM never receives arbitrary shell access or account secrets. Reviewer sees actual child statuses and whether external actions are pending; it may request evidence follow-ups but cannot execute an external action. Each child runs independently and uses its own prompt. Data dependencies across arbitrary sequential tasks are not inferred automatically; where research must inform a specific downstream campaign or build, explicitly submit a follow-on objective with the downloaded findings or create a reviewed workflow adapter later.

The status "done" means processing/report generation is complete, not that all recommendations were executed or that pending external actions have been approved.

## 7.2 First fully unattended research/strategy goal

Dashboard → Delegated objective:

```text
Identify one realistic business opportunity for an experienced data engineer
in the Philadelphia suburbs. Study evidence of demand and existing solutions,
estimate practical costs and barriers, assess competing alternatives,
and prepare a prioritized validation checklist. Do not contact third parties,
post content, purchase anything, or write code. Verify claims and highlight
evidence gaps. Deliver a concise recommendation and reasons not to proceed.
```

Watch the parent produce up to four child jobs. Leave browser closed while work runs. Expect parent waiting_children → waiting_review → optional additional research/analysis → done. Read final review and inspect individual reports. Results are offered as downloadable text. A final review with missing evidence is a legitimate result, not proof of market readiness.

## 7.3 Mixed business + software objective

Before this test the intended Google, LinkedIn and sandbox GitHub connections should have been individually accepted. Use **WRITES_ENABLED=0** during initial combination; planning and local tasks still function.

```text
For a proposed B2B service that automates recurring spreadsheet reporting:
(1) research the public competitive landscape and pricing,
(2) analyze a plausible initial customer segment and key validation questions,
(3) create a truthful LinkedIn educational post draft describing the problem
without claiming a completed product,
(4) draft a small sandbox calculator engineering request with acceptance tests.
Do not publish, email, merge or deploy. Assess risks and identify open decisions.
```

Check all child work and specs. Because the engineering and social jobs are external proposals, they remain in the approval queue. Approve only if you actually wish to perform those actions. For this exercise deny them if not needed. Re-enable writes only for a specific legitimate approval window.

## 7.4 Test failure handling

- Cancel a queued job; verify it never submits. For a remote job, use its provider cancellation path below (may incur consumed tokens).
- Pause new work on dashboard. New model starts, schedule enqueue and approved writes stop; already-running model requests may be polled/completed and can still produce proposals. Resume only after reviewing the queue.
- Restart worker during a remote job: saved response ID persists.
- Deliberately submit Finance CSV with nonnumeric amount, verify job fails clearly.
- Temporarily set daily model call limit below your existing count, recreate worker and queue a job; it should wait until the next local day or a reviewed limit increase. Restore limit after test. No automatic increase.
- Change a calendar/social/GitHub target only when no pending actions remain; approved payload mismatch should refuse. Never use this check as a way to force an unauthorized action.

## 7.5 Goal templates to reuse

| Objective | Expected deliverables |
|---|---|
| Assess a local acquisition | Current comps, economics, gaps, due diligence checklist |
| Validate a software market | Competitor evidence, assumptions, customer discovery plan |
| Plan a launch | Research, positioning, content draft, launch task ledger |
| Improve a reporting application | Engineering spec + approved draft PR, review and testing |
| Prepare weekly household operations | Calendar briefing, meal/maintenance tasks, budget CSV analysis |
| Monitor customer support | Labeled inbox summary, reply drafts, escalation task |
| Review sales progress | Public leads, local pipeline statuses, priorities |
| Operational review | Recent jobs and approvals, tasks, real calendar, concise daily brief |

Build each recurring activity from these job types rather than designing a new agent framework for every problem.

**Gate 7:** one independent research objective and one cross-function objective complete; child jobs and reviewer traceable; no unapproved external writes; queue survives restart and pauses; failures visible.

---

# Phase 8 — Always-on operations, alerts, security and recovery

**Goal:** use the full accepted suite daily with minimal manual prompting, mobile/private review and proven recovery. **Time:** 60–120 min plus one week supervised burn-in. **Incremental:** ~$1–$5/month encrypted off-site backup, $0–$8/month private networking, ~$5–$20 additional routine usage. **Cumulative:** ~$51–$203/month at moderate usage, potentially higher; review actual spend.

## 8.1 Schedule recurring work

On widma-server, review `config/schedules.json`. Restore original full schedule if modified in Phase 3. Review each entry's kind, time and exact prompt. Add your own recurring goals using this schema; ensure unique name, valid weekday abbreviations and HH:MM.

```json
{
  "name": "thursday-opportunity-review",
  "days": ["Thu"],
  "time": "07:00",
  "kind": "objective",
  "prompt": "Review a narrow software market; research evidence, assess alternatives and produce a validation plan. No contacting or publishing."
}
```

Append as an additional object inside the root array, separated by commas; choose 1–2 weekly expensive objectives initially. Do not replace the whole schedule with this single object.

```bash
cd /opt/ops
python3 -m json.tool config/schedules.json >/dev/null
nano .env
# SCHEDULES_ENABLED=1
# WRITES_ENABLED=1 only after all enabled write adapters passed tests
# DAILY_MODEL_CALL_LIMIT=12, MAX_ACTIVE_MODEL_JOBS=2 initially
sudo docker compose up -d --force-recreate
sudo docker compose ps
```

Unaccepted provider flags must remain 0. The worker skips scheduled integration-specific jobs when disabled. Important: enabling writes globally does not auto-approve pending actions; it permits only explicitly approved writes. Leave global writes off when you don't need them, or keep enabled after the supervised test and use approval/revoke. Previously approved actions may run when writes re-enable, so review the queue first.

Default operation:
- Monday 06:00 local: acquisition market scan; 06:30 daily briefing.
- Weekdays 08:00 and 14:00: labeled inbox triage; 17:30 executive review.
- Wednesday 09:00: content draft.
- Any time: submit objective once and walk away.
- You open dashboard only to inspect reports, approve/deny external actions and make decisions. No browser session required to execute scheduled jobs.

Daily allowance is shared by recurring and manual jobs. If a complex objective fills the queue, later jobs wait. Do not increase limits until at least one week of measured usage.

## 8.2 Optional mobile private access (recommended)

The SSH tunnel is free for PC use on your home LAN. To use the dashboard from your phone without public exposure, use **Tailscale Serve** privately, not Tailscale Funnel and not a public reverse proxy. The existing Docker loopback bind remains unchanged.

1. Create/sign in to Tailscale and review eligibility. Personal plan is for eligible personal use; budget $8/user/month Standard for business usage if applicable.
2. Check **widma-server** for an existing Tailscale setup:

```bash
command -v tailscale || true
systemctl is-active tailscaled || true
```

If already installed and connected, leave its configuration/identity alone. If not installed, and your Arch package database is current, install only this missing package:

```bash
sudo pacman -S --needed tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

If Arch reports stale packages, schedule maintenance instead of doing a partial update, as in Phase 0. Open the displayed authorization link on your PC; use your authorized account. In Tailscale administrator console, enable MagicDNS and HTTPS certificates as required, restrict tailnet access to your authorized devices/users and enable account MFA. If already using tags or ACLs, review them rather than overwriting them. Tailscale Serve's HTTPS hostname may be included in public certificate-transparency records; choose non-sensitive tailnet/device naming.

3. Inspect existing Serve configuration and port choice before creating a listener:

```bash
tailscale status
tailscale serve status
```

Use a dedicated HTTPS listener on **8443** rather than the default 443 (which may already serve other household services). If 8443 is already configured, choose a free Tailscale HTTPS port without changing existing listeners. On widma-server:

```bash
sudo tailscale serve --bg --https=8443 http://127.0.0.1:18780
tailscale serve status
```

Use the exact private HTTPS URL and port returned by Serve. Install Tailscale on your iPhone and laptop, sign into the same authorized tailnet, then open the URL. Use application Basic Auth (operator / generated password) as another boundary. Verify access works on authorized devices, and is unavailable to a device outside the tailnet. Never enable Funnel, public DNS forwarding or router port forwarding. Keep port 18780 bound to 127.0.0.1. If you changed it in Phase 1, use your actual backend port here. Do not enable subnet routes, exit nodes or Tailscale SSH unless needed for other reviewed use cases.

Official references: [Arch Tailscale package](https://archlinux.org/packages/extra/x86_64/tailscale/), [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve), [pricing](https://tailscale.com/pricing).

## 8.3 Telegram status alerts (no sensitive details)

1. In Telegram, use official **@BotFather** → /newbot, give a name/username. Copy bot token into password manager. Do not share it.
2. Open your own new bot privately and send a message such as `start`. To retrieve your private chat ID safely on PC, use the local PowerShell below. The token is typed locally; no browser URL history needed.

```powershell
$BotToken = Read-Host "Your Telegram bot token"
$r = Invoke-RestMethod "https://api.telegram.org/bot$BotToken/getUpdates"
$r.result | ForEach-Object { $_.message.chat | Select-Object id,type }
```

Use only chat type private and the ID of your own conversation. If empty, send a new bot message and rerun. Do not add bot to groups. On widma-server set in .env `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID`. Recreate containers.

```bash
cd /opt/ops
sudo docker compose up -d --force-recreate
```

Next completed/failed job sends minimal ID/kind/status and pending count, not emails, reports or account data. Notification retries can occasionally duplicate a message if interrupted; no external business action is repeated. Review actual results on private dashboard. The bot is notification-only; it does not accept commands or approvals over chat. [Telegram Bot API](https://core.telegram.org/bots/api).

## 8.4 Independent host health monitor

This probes the dashboard's loopback health endpoint from the Arch host, independently of the worker container. It reads OPS_DASHBOARD_PORT from .env (default 18780) and sends state-change Telegram alerts if configured. Once off-site backup is configured, it also flags a missing/stale successful-backup marker older than 36 hours.

```bash
cd /opt/ops
sudo install -m 0644 scripts/ops-health.service /etc/systemd/system/ops-health.service
sudo install -m 0644 scripts/ops-health.timer /etc/systemd/system/ops-health.timer
sudo systemctl daemon-reload
sudo systemctl enable --now ops-health.timer
sudo systemctl start ops-health.service
sudo systemctl status ops-health.timer --no-pager
sudo journalctl -u ops-health.service -n 20 --no-pager
```

Expected: health monitor prints healthy; first state transition alerts if configured. With writes and schedules disabled for the test, stop **only** worker for >5 minutes to simulate a stale heartbeat. The monitor should report unhealthy at its next interval. Start worker and confirm recovery alert, then restore your intended config. Never stop Docker globally.

```bash
cd /opt/ops
sudo docker compose stop worker
# Wait >5 minutes and run the monitor, then restart just this worker.
sudo systemctl start ops-health.service
sudo docker compose start worker
sleep 20
sudo systemctl start ops-health.service
```

The standalone monitor cannot report a whole-server power outage, home internet outage, or failure that prevents the monitor itself from running. If available, use an existing always-on **separate** trusted device or an external private monitoring service for end-to-end availability checks through your authorized tailnet to the HTTPS URL's /health path. Grafana/Loki on widma-server is useful for metrics/logs but will also go offline when that machine does. Do not expose the dashboard publicly to enable monitoring; you can use your existing Docker logging stack voluntarily without attaching the app to any Home Assistant networks or passing Grafana credentials into the agent. Consider a UPS, automatic power recovery in BIOS, and normal Arch/Docker maintenance to improve uptime. A Raspberry Pi or monitoring service outside the server is optional, not assumed. The application resumes persisted work after the host comes back; today's scheduled jobs catch up, not previous days' jobs. Remote AI/CI requests may continue independently of the home server.

## 8.5 Backups and recovery (home-server specific)

**Local backup is not a disaster-recovery copy.** The worker creates a consistent SQLite online backup at its first cycle each day (retains seven dated copies); these reside on the same server and disk. Protect the data against disk failure, theft, and accidental deletion with an independent encrypted off-site repository. Reuse your existing backup system if it already provides equivalent verified off-site encrypted recovery and captures a consistent DB export; otherwise use the following Restic + dedicated S3 bucket setup. No AWS compute instance is created.

### 8.5.1 Create and verify a local backup first

On widma-server:

```bash
cd /opt/ops
sudo docker compose exec -T worker python app.py backup /data/backups/pre-go-live.db
sudo ls -lh data/backups/
```

Expected Backup verified (the application runs SQLite's integrity check). The application's database contains private data. Store off-site copies in encrypted owner-controlled storage only. The backup is separate from .env, OAuth credentials and configuration; these also need encrypted recovery. Keep a secure copy of the deployment ZIP in addition to backups.

For a simple one-time test, stage a copy readable only by your authorized host user.

```bash
sudo install -m 0600 -o "$USER" -g "$(id -gn)" \
  data/backups/pre-go-live.db "$HOME/pre-go-live.db"
```

**PC PowerShell:** download into an encrypted disk/vault location, not a public/shared folder. Reuse your existing SSH destination.

```powershell
$OpsHost = "john@widma-server"
scp "${OpsHost}:/home/john/pre-go-live.db" .
```

Verify integrity using Python on your PC in the activated Conda env if installed in Phase 4:

```powershell
conda activate ai-ops
python -c "import sqlite3; c=sqlite3.connect('pre-go-live.db'); print(c.execute('PRAGMA integrity_check').fetchone()); print(c.execute('SELECT count(*) FROM jobs').fetchone()); c.close()"
```

Expected ('ok',), job count. Delete only the temporary transfer copy from the server after confirming the encrypted stored copy (never the application's DB).

```bash
rm "$HOME/pre-go-live.db"
```

You can avoid transferring plaintext copies altogether using the following authenticated encrypted Restic repository.

### 8.5.2 Automated encrypted off-site backup (recommended)

Restic encrypts contents on widma-server before sending them to S3. S3 is storage only. Daily backups retain seven daily, four weekly and six monthly snapshots in a dedicated repository. A small 10 GB repository costs about $0.23/month in S3 Standard storage plus requests and potential restore traffic; budget $1–5 initially and monitor actual bill. Existing off-site backup capabilities may be used instead; if so, do not configure these scripts as a duplicate service.

1. In [AWS S3 console](https://s3.console.aws.amazon.com/s3/home), create a **dedicated general-purpose private bucket**, region us-east-1 (N. Virginia), choose a unique bucket name, e.g. `widma-ops-backups-YOUR-UNIQUE-SUFFIX`. Leave Block all public access enabled, bucket owner enforced, default encryption SSE-S3. Confirm the name/region and create. For this dedicated initial restic repository leave versioning disabled to make costs predictable; if versioning is enabled by policy, define reviewed noncurrent-version retention, because restic pruning alone will not reap older object versions. Don't set an expiration rule that deletes current repository data.
2. AWS IAM → Policies → Create policy → JSON. Replace **YOUR_ACTUAL_BUCKET_NAME** in both ARNs with your unique created bucket, then create policy named **WidmaOpsBackupOnly**. This is restricted to one bucket; DeleteObject is needed for restic lock removal/pruning, never business data. A dedicated principal is safer than reusing an admin key.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation", "s3:ListBucketMultipartUploads"],
      "Resource": "arn:aws:s3:::YOUR_ACTUAL_BUCKET_NAME"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"],
      "Resource": "arn:aws:s3:::YOUR_ACTUAL_BUCKET_NAME/*"
    }
  ]
}
```

3. IAM → Users → Create user **widma-ops-backup**; do not enable console access. Attach only the new policy. In that user's Security credentials → Create access key → application running outside AWS, copy Access key ID and Secret access key securely. Use MFA for human AWS administration. Create AWS budget alerts at $5 and $10/month for storage; budget alerts aren't hard spending caps. Never provide this key to models, GitHub Actions or the worker/dashboard.
4. On widma-server, install Restic only if it is absent and the host is current (Arch package source: [restic](https://archlinux.org/packages/extra/x86_64/restic/)). If package install would require a sensitive host upgrade, plan maintenance as in Phase 0.

```bash
command -v restic || sudo pacman -S --needed restic
sudo install -d -o root -g root -m 0700 /etc/ai-ops-backup
sudo test -e /etc/ai-ops-backup/restic.env || sudo install -m 0600 /dev/null /etc/ai-ops-backup/restic.env
sudo nano /etc/ai-ops-backup/restic.env
```

This creates the environment file only if absent, then opens it for editing. If re-running setup, retain valid existing credentials. Set these exact lines with real values:

```dotenv
AWS_ACCESS_KEY_ID=YOUR_IAM_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY=YOUR_IAM_SECRET_ACCESS_KEY
AWS_DEFAULT_REGION=us-east-1
RESTIC_REPOSITORY=s3:s3.us-east-1.amazonaws.com/YOUR_ACTUAL_BUCKET_NAME
RESTIC_PASSWORD_FILE=/etc/ai-ops-backup/restic-password
```

5. Generate a strong repository encryption password in your own password manager. Save it there independently of the server; losing this password means **backups cannot be decrypted**, even with AWS access. Create the root-only password file containing only that password (single line). Keep the backup IAM credential separately in your vault so you can restore on a replacement server. Do not place either file inside /opt/ops, Docker mounts, restic repository, Git, OpenBao (unless you have independently verified its recovery/unseal keys), or model prompts.

```bash
sudo test -e /etc/ai-ops-backup/restic-password || sudo install -m 0600 /dev/null /etc/ai-ops-backup/restic-password
sudo nano /etc/ai-ops-backup/restic-password
sudo chmod 600 /etc/ai-ops-backup/restic.env /etc/ai-ops-backup/restic-password
```

6. Initialize the new Restic repository **once**. Use a root subshell that loads only your trusted root-owned backup environment; do not export keys into your normal shell history. If the repository already exists, use snapshots to confirm access, never initialize another copy accidentally.

```bash
sudo bash -c 'set -a; source /etc/ai-ops-backup/restic.env; set +a; restic init'
sudo bash -c 'set -a; source /etc/ai-ops-backup/restic.env; set +a; restic snapshots'
```

Expected created restic repository and initially empty snapshot list. If access denied, verify bucket name, region, IAM policy and keys. Never broaden IAM to administrator or make bucket public.

7. Configure the supplied automated service/timer. The script obtains a fresh consistent DB export using the existing worker, then backs up that **export only**, .env, OAuth secrets, config, source and installation assets. It does not copy a live SQLite/WAL file or the backup repository password. After the backup it applies tag-scoped snapshot retention. It writes a successful-backup timestamp only on full success; independent health monitoring can flag stale backups. Do not run a second backup agent using this same restic repository without coordinating.

```bash
cd /opt/ops
sudo install -m 0644 scripts/ops-backup.service /etc/systemd/system/ops-backup.service
sudo install -m 0644 scripts/ops-backup.timer /etc/systemd/system/ops-backup.timer
sudo systemctl daemon-reload
sudo systemctl start ops-backup.service
sudo journalctl -u ops-backup.service -n 50 --no-pager
sudo systemctl status ops-backup.service --no-pager
sudo bash -c 'set -a; source /etc/ai-ops-backup/restic.env; set +a; restic snapshots --tag ai-ops'
sudo systemctl enable --now ops-backup.timer
sudo systemctl list-timers ops-backup.timer
```

Expected: Backup verified, saved snapshot, encrypted backup succeeded, timer scheduled daily at 03:30 Eastern (+ up to ten minutes jitter). This is a oneshot service: inactive (dead) after a successful run is normal; confirm exit status and journal. If the worker isn't running, the backup intentionally fails rather than transmitting an old export as new. Inspect the journal and restart only the affected project. No public port needed.

Run this supervised maintenance monthly (or weekly for bigger repos) after confirming snapshots exist, not concurrently with backup:

```bash
sudo bash -c 'set -a; source /etc/ai-ops-backup/restic.env; set +a; restic prune; restic check'
```

Restic forget drops old snapshots, prune reclaims unreferenced data. This is restricted to the dedicated repo, so do not use a repo storing unrelated backup snapshots. Monitor S3 billing; retain an independent encrypted copy/vault backup if desired. A credential with object delete permission can delete backups if compromised; restrict its access and consider S3 versioning with noncurrent retention for additional protection if acceptable. See [Restic S3 setup](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#amazon-s3), [retention and prune](https://restic.readthedocs.io/en/stable/060_forget.html), [S3 pricing](https://aws.amazon.com/s3/pricing/), [AWS scoped bucket permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_s3_rw-bucket.html).

### 8.5.3 Perform a real off-site restore test safely

Restore the latest snapshot into an isolated root-only directory on widma-server; **do not start another worker or live Compose stack**. The restored files include account tokens, so use root-only access. Choose a new temporary directory; do not overwrite live data. If the mkdir command reports File exists, stop and choose another unused directory and substitute it in the remaining commands.

```bash
sudo mkdir -m 0700 /var/tmp/ai-ops-restore-test
sudo bash -c 'set -a; source /etc/ai-ops-backup/restic.env; set +a; restic restore latest --tag ai-ops --target /var/tmp/ai-ops-restore-test'
sudo python3 -c "import sqlite3; c=sqlite3.connect('/var/tmp/ai-ops-restore-test/opt/ops/data/backups/offsite-current.db'); print(c.execute('PRAGMA integrity_check').fetchone()); print(c.execute('SELECT count(*) FROM jobs').fetchone()); c.close()"
sudo ls -l /var/tmp/ai-ops-restore-test/opt/ops/compose.yaml
```

Expected ('ok',), plausible job count, restored config/assets. Verify .env and secrets exist without printing values. Immediately after verification remove the temporary recovered copy containing secrets (explicitly this test path only): `sudo rm -rf -- /var/tmp/ai-ops-restore-test`. Keep the encrypted source backup. Do not run the restored project. If local paths differ because your restic version uses relative restore mapping, inspect the staged directory with sudo find, then use the located export; never direct restore at /opt/ops. Repeat a restore test quarterly.

### 8.5.4 Actual recovery after database corruption or server replacement

If the home server itself is lost, restore the encrypted repo to an isolated path on a replacement trusted host using its separately vaulted credentials/password, install Docker/Compose, and use the Phase 0–1 mounting and ownership conventions. Ensure the original host cannot run live jobs concurrently with a restored copy. Immediately quarantine restored jobs and disable schedules/writes. Confirm only one operational worker before resuming. Do **not** boot a restored disk snapshot/backup that contains a running Docker stack and live credentials with unrestricted network access.

For a DB-only restore on the original Arch server, only after owner explicitly decides to restore the specific verified backup (example below uses pre-go-live.db):

1. Edit .env, set SCHEDULES_ENABLED=0 and WRITES_ENABLED=0. Stop the project's worker and dashboard. If automated backup is enabled, pause its timer during recovery so it cannot back up a half-restored state.
2. Preserve the damaged database and any WAL/SHM files (do not destroy them before inspection). Restore known-good export. Quarantine old jobs/actions to avoid replay of previously executed writes.

```bash
cd /opt/ops
sudo systemctl stop ops-backup.timer  # only if configured
# Wait for an in-progress backup to finish (check status) before continuing.
sudo docker compose down
sudo mkdir -p data/recovery-original
sudo cp -a data/ops.db* data/recovery-original/ 2>/dev/null || true
# Replace source only with an explicitly chosen verified DB backup.
sudo install -m 0600 -o 10001 -g 10001 data/backups/pre-go-live.db data/ops.db
sudo rm -f data/ops.db-wal data/ops.db-shm
sudo docker compose run --rm --no-deps worker python app.py quarantine-restored
sudo docker compose up -d
```

Use the same process for an off-site restored export by substituting its verified staged path as the source. Restore any changed config/credentials carefully, keeping schedules/writes disabled, permissions 0600/0700 and UID/GID 10001 for data/secrets. Quarantine cancels unresolved local jobs, marks pending/approved/uncertain external actions for manual reconciliation, and pauses new work. Remote model requests and GitHub runs already submitted can continue independently; inspect stored response IDs and actual provider results, reconcile sent messages/appointments/posts/PRs, then manually create fresh tasks only where still needed. Restore does not undo an external send or post. Resume after checking configuration, provider outcomes and private access; restart backup timer if used, run and verify one fresh encrypted backup.

## 8.6 Operational controls and review

| Control | Behavior |
|---|---|
| Pause new work | Stops scheduled queueing, new model starts and external writes; remote jobs may finish |
| WRITES_ENABLED=0 | Stops external writes globally while research and drafts continue |
| Deny | Proposal never executes |
| Revoke | Only approved but not yet executing; cannot undo an action already sent |
| Uncertain | Provider write may or may not have happened; no automatic retry; check provider |
| Mock/live separation | Mode tagged; archive test DB; mock approvals cannot execute live |
| Per-day request/write caps | Work waits when caps reached; not a guaranteed spending ceiling |
| API key revocation | Emergency provider protection; running remote/CI jobs may still need explicit cancel |
| Audit events | Durable queue, approvals, status changes, write attempts |
| Health | Dashboard heartbeat + independent host systemd alert + optional off-site private uptime check |

**First 7 days:** keep 1–2 scheduled research assignments/week and 1–2 inbox triage/day. Check every output. Measure false replies, citation validity, missed tasks, duplicates, token cost and time saved. Do not expand scope until at least 10 reviewed actions and 10 researched reports perform acceptably. Keep all external writes approval-gated in this deployment; routine internal analysis and task creation are unattended. If eventually introducing automatic low-risk writes, implement a narrow deterministic allowlist, bounded recipient/category, rate cap, and rollback/monitoring rather than relaxing global approval logic.

**Weekly 10-minute operating checklist:** inspect failed/uncertain jobs, approval queue, token/runner actual billing, research citations, OAuth/token renewal dates, audit log, backup existence, server disk/RAM, other Docker workloads and health alerts. Update goals and constraints in config. Do not add secrets to notes, policy or model inputs.

**Monthly maintenance:**
- Review actual AI/token costs against estimates; increase only the relevant limit if justified.
- Rotate expired API keys, LinkedIn session, GitHub PAT; update secret on worker then recreate, never leak to logs. Google token invalidation requires new consent.
- Apply Arch security updates in a planned host-wide maintenance window: confirm a verified off-site backup and other-service recovery procedures, stop only affected workloads if necessary, run a normal full pacman -Syu upgrade, and reboot if needed; never perform a partial upgrade or unexpected Docker-daemon restart on the shared household server. Check all services after maintenance.
- Rebuild current reviewed container image, test offline regression suite, repeat basic provider acceptance; pin known-good base image digest and GitHub action SHAs for controlled upgrades.
- Check data retention. The local DB contains prompts/results/email content; archive or purge through an explicitly reviewed maintenance operation. There is no automatic deletion of business data.
- Review provider versions/terms and privacy agreements. In production with customer data, obtain needed consents and contracts; enable data controls in your provider plan. Background API requests store response state to retrieve later, so do not use this path under a zero-data-retention requirement without confirming allowed provider configuration.

---

# Runbook: everyday use and troubleshooting

## Start, stop, update

All on widma-server via SSH:

```bash
cd /opt/ops
sudo docker compose ps
sudo docker compose logs --tail=100 worker
sudo docker compose logs --tail=100 dashboard
sudo docker compose exec worker python app.py status
curl -fsS http://127.0.0.1:18780/health
# After editing .env (restart alone does not reload environment):
sudo docker compose up -d --force-recreate
# After reviewed code update:
python3 -m unittest discover -s tests -v
sudo docker compose up -d --build
# Emergency local pause, then stop if necessary:
sudo docker compose stop worker
```

Stopping local worker does not automatically cancel provider jobs or GitHub Actions. Cancel active GitHub run from Actions UI; for an active OpenAI job whose ID is in dashboard use:

```bash
sudo docker compose exec worker python app.py cancel-remote JOB_ID
```

Replace JOB_ID with actual local 16-character job ID, not raw response ID. Only use while remote; check provider status and usage afterwards. If worker is stopped, use `sudo docker compose run --rm --no-deps worker python app.py cancel-remote JOB_ID`. A race where remote job already finished requires inspecting result/provider, not repeatedly canceling. No guarantee of refund for tokens consumed before cancellation.

For a server that has lost its network or a suspected credential leak, disable writes and schedules, stop worker, revoke affected keys/token grants, cancel remote jobs at providers, rotate dashboard credentials, inspect audit logs, and notify relevant owners as appropriate.

## Symptom → exact next check

| Symptom | Check and resolution |
|---|---|
| Dashboard unreachable | SSH tunnel process active, widma-server resolves to actual LAN/private address, SSH auth and LAN/tailnet connectivity, `docker compose ps`, host loopback curl health. Do not expose 18780 or change existing services. |
| 401 dashboard | Username operator, password from private .env; browser may cache old Basic auth. Open private window after rotating; confirm .env recreated. |
| 503 dashboard or unhealthy | Wait for worker initialization; logs, directory owner UID/GID 10001, disk space, heartbeat; verify worker container running. |
| Permission denied on /data or /secrets | widma-server: `sudo ls -ld data secrets`, owner 10001, group 10001, chmod 700 dirs, token 600. Do not chmod 777. |
| Jobs remain queued | Paused? matching live/mock mode? daily count reached? active limit reached? worker heartbeat? Check dashboard daily model activity. Limits reset local midnight; cancel excess queued jobs. |
| API request fails 400 | Verify model supports background, structured schema and web search as appropriate; use current API docs, confirm exact model IDs. Config reload via recreate. Check provider request logs with ID if recorded. |
| API 401/403 | Key project permissions, project access, billing and correct API model; don't paste secrets into logs. Rotate and reload if needed. |
| API 429 | Rate limit or credit/quota; review usage, lower concurrency/defer work. No blind automatic resubmission. |
| Research missing citations | Explicit unverified flag; narrow question, require sources, rerun after checking primary evidence. |
| Inbox nothing found | Label agent, unread, current within 7 days, matching GMAIL_ACCOUNT, token file present, previously scanned message IDs excluded; send a *new* test email. |
| Google 401/403 | Correct account; token scopes; OAuth Testing seven-day expiration; admin approval; regenerate token with proper scopes and copy. |
| Post fails | Verify LinkedIn product access, scope w_member_social, member URN, token expiry, supported API version. Inspect actual feed before any new action. |
| Calendar overlap/refusal | Compare approved time zone/offset and selected calendar; choose different non-overlapping time. If uncertain, inspect actual calendar before reconciliation. |
| Engineering dispatch fails | Token restricted to exact repo with Actions write permission, correct ref, workflow file on default branch, Actions enabled. Check provider run list before new dispatch. |
| GitHub CI failed | Select exact run, inspect failing step, check API key/project credits and workflow action permissions, correct actual test command. If branch exists or PR failed, resolve manually. Generated changes not merged. |
| Uncertain write | Check Gmail sent, calendar, LinkedIn feed, GitHub run/branch; only then mark reconciled. Create fresh independently reviewed proposal only if still needed. |
| Telegram no notifications | Send /start in private chat; confirm token/chat ID, bot not blocked; no private contents sent. Check health service logs; job alerts on completed/failed live jobs. |
| Systemd monitor unavailable | widma-server: `sudo systemctl status ops-health.timer`, journalctl service; Host-local monitor cannot detect whole-host outage; use separate trusted device/external private monitoring. |
| Bill higher than forecast | Pause schedules/writes, cancel nonessential provider runs and CI, inspect actual usage and long-context charges; lower caps/model cost; disable auto-recharge. |
| Off-site backup missing/stale | `sudo systemctl status ops-backup.timer`, `sudo journalctl -u ops-backup.service -n 60 --no-pager`; worker healthy? IAM key valid? restic repository password available? S3 region/bucket correct? Run manual service; verify snapshot and restore. Do not silently reuse stale exports. |
| Port collision | Check host `sudo ss -ltnp`, change only OPS_DASHBOARD_PORT in .env, recreate only widma-ai-ops; update tunnel/Serve URL. Container remains on 8080. |
| High host load or OOM | `free -h`, `sudo docker stats --no-stream`, `sudo docker compose ps`; pause work and lower concurrency; check Home Assistant and other services remain healthy. Review memory/CPU caps before changing them; do not restart global Docker. |
| Disk pressure | `df -h`, backups and Docker usage. Archive safely; never delete active database/volumes blindly. |

## Upgrade and rollback

Before editing core app or workflow:
1. Record current repo/package version, take verified DB backup and encrypted off-site snapshot, save .env securely.
2. Run all offline tests; use a scratch mock copy for new workflows.
3. Stop worker, update reviewed source/config, rebuild, run smoke tests in mock with distinct data, then restart live only after migration checks. The shipped schema is initial version; future schema changes require explicit migrations (not automatic destructive changes).
4. Re-run each affected real provider acceptance gate. Keep old image/source and backup available.
5. On failure, stop worker, restore known-good code/config and if necessary verified database under quarantine. Do not replay old approvals.

---

# Expand without turning the system into an unrestricted agent

This suite is functional within its implemented provider surface. The right next extensions are **specific, authorized APIs** rather than giving an LLM a browser with your passwords and a blanket goal.

For every new integration, follow the same contract:
1. Define read and write actions (typed schema, fixed target/method, response ID).
2. Register provider credentials under narrowly scoped service/account access; never include credentials in model context.
3. Add read-only job type; prove live read.
4. Draft potential write payload. Store immutable proposal linked to job and source record; validate expected account and payload.
5. Add explicit approved executor, attempt count, idempotency where supported, uncertain outcome reconciliation; no retries on ambiguous non-idempotent writes.
6. Add local mock tests: malformed model output, permission denial, duplicate, pause, retry, crash/restart, wrong target, budget. Live test with sandbox record.
7. Add schedule and independent failure monitoring after real acceptance; document account renewal and costs.

Specific extension priorities:
- **Social operations:** authorized Meta professional-account publishing/insights, LinkedIn organization page/analytics scopes; each has separate product/access approvals. Use platform export for analytics until permitted. [Instagram content publishing](https://developers.facebook.com/documentation/instagram-platform/content-publishing).
- **CRM:** HubSpot or similar CRM API. The local prospect pipeline is enough to start; replace local write with explicit create/update-record proposal on authorized CRM, with dedupe by source ID.
- **Outlook:** Microsoft Graph delegated Mail.Read and Mail.Send as appropriate; use dedicated mailbox and copy the approval behavior. [Outlook mail API](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview).
- **Team operations:** Slack/Teams alerts and approvals with allowlisted identity, calendar attendees only after explicit review; per-user OAuth and access separation if shared.
- **Home/life:** read-only Home Assistant status adapter limited to household tasks you want; add approved automation actions only for non-safety-critical devices and no general command access. Keep actual home network private; do not expose HA token publicly.
- **Data workflows:** scheduled authorized reports from your owned warehouse, least-privileged read-only access, aggregate only required fields.
- **Accounting:** reconcile authorized exports first; integrate a scoped read-only accounting endpoint if needed, never allow agent banking transfers.
- **Scaling:** if multiple business ventures/accounts/users run simultaneously, introduce tenant IDs and separate credentials/state/retention, Postgres and durable queue with explicit leases before increasing worker replicas. Current single-owner deployment is not designed for multi-tenant isolation.

These are extension interfaces, **not prebuilt live adapters** in this ZIP. Implement only the services your real operations need. This avoids paying for a dozen platforms before you have work for them.

---

# Go-live acceptance checklist — Phase 8 baseline

Do not declare the entire suite operational until every applicable enabled item passes:

- [ ] Offline regression tests and sample repo test pass.
- [ ] Dedicated Docker project on widma-server with no exposed dashboard port, SSH/tailnet protection and shared-host headroom checked.
- [ ] Private dashboard works from PC (and phone if enabled); heartbeat healthy.
- [ ] Real hosted Sol and Astra jobs finish; no mock artifact masquerades as live.
- [ ] Research task sources checked against claims and publication dates.
- [ ] Scheduled job runs exactly once per day; no browser session required.
- [ ] Local task and lead pipeline status survive restarts.
- [ ] Finance CSV exact cents aggregation test passes; no financial writes.
- [ ] Google OAuth durable/renewal documented; inbox draft targets original thread.
- [ ] Deny test sends nothing; approved test sends one reply; no replay.
- [ ] Test calendar event approved once, conflict rejected.
- [ ] LinkedIn developer account authorized, one approved real post confirmed; if blocked, keep disabled.
- [ ] GitHub sandbox run tests and creates draft PR with correct diff; no merge/deployment.
- [ ] Objective planner delegates children, reviewer synthesizes and flags limitations; follow-up bounded.
- [ ] Pause, write toggle, daily limits, uncertain reconciliation, remote job cancellation understood.
- [ ] Status notifications and host health alert tested; whole-host outage limitation accepted or external private monitor installed.
- [ ] Consistent local DB export checked, independent encrypted off-site snapshot backed up and restored in isolated test path, backup timer and stale alert verified (or existing equivalent backup solution validated).
- [ ] All configured provider usage/cost alerts active; review actual receipts after one week.
- [ ] Account/token renewal calendar and weekly review established.
- [ ] Every enabled connector is authorized; explicit known limitations documented.

**Definition of done:** you can leave your computer shut down, recurring tasks still run, submit a new objective and return to its verified deliverables, review your labeled inbox and personal/operational tasks, approve specific business communications and scheduling, and receive tested draft software PRs. The system persists state, exposes failures, never presents a dispatch or draft as an executed action, and preserves human control of consequential external writes. The provided app is the starting release of that operational system; live acceptance gates are the criteria for calling your own deployment ready.

## Retiring the platform

If you no longer want it, disable schedules and writes, cancel remote jobs, stop the widma-ai-ops Compose project from /opt/ops, securely export records, revoke only this application's OpenAI/Google/LinkedIn/GitHub/Telegram credentials, stop and disable its two ops-health/ops-backup timers/services if installed, remove **only** the Tailscale Serve listener you added (e.g. `sudo tailscale serve --https=8443 off`; check status first), preserve desired encrypted backups, and remove the dedicated backup bucket/credentials only after explicitly deciding retention and verifying another encrypted copy. Do not stop the Docker daemon, remove Home Assistant or sibling containers, remove a shared Tailscale device, wipe the server, or run system-wide prune. Keep unrelated home services and data untouched. Check provider billing; off-site object storage, API charges and runner jobs can continue independently. Stop the local stack without deleting the application data by default.
---

# Reference documentation

- [OpenAI model pricing](https://developers.openai.com/api/docs/pricing)
- [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) and [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
- [OpenAI Responses background](https://developers.openai.com/api/docs/guides/background), [hosted web search](https://developers.openai.com/api/docs/guides/tools-web-search), [structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [persistent reasoning beta](https://developers.openai.com/api/docs/guides/persistent-reasoning)
- [Arch Docker Compose](https://archlinux.org/packages/extra/x86_64/docker-compose/), [Arch rolling-release maintenance](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported), [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/), [Docker Compose service resources](https://docs.docker.com/reference/compose-file/services/)
- [Restic S3 and encrypted repositories](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html), [Restic retention](https://restic.readthedocs.io/en/stable/060_forget.html), [AWS S3 pricing](https://aws.amazon.com/s3/pricing/)
- [Google installed application OAuth](https://developers.google.com/identity/protocols/oauth2/native-app), [OAuth token expiration](https://developers.google.com/identity/protocols/oauth2), [Gmail scopes](https://developers.google.com/workspace/gmail/api/auth/scopes), [Calendar scopes](https://developers.google.com/workspace/calendar/api/auth)
- [LinkedIn Posts API](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api), [Share on LinkedIn](https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/share-on-linkedin), [OIDC](https://learn.microsoft.com/en-us/linkedin/consumer/integrations/self-serve/sign-in-with-linkedin-v2)
- [GitHub Actions workflow API](https://docs.github.com/en/rest/actions/workflows), [Codex Action](https://github.com/openai/codex-action), [runner rates](https://docs.github.com/en/billing/reference/actions-runner-pricing)
- [Tailscale pricing](https://tailscale.com/pricing), [Serve](https://tailscale.com/docs/reference/tailscale-cli/serve)
- [Telegram Bot API](https://core.telegram.org/bots/api)

End of Part I: deployed baseline. Continue to Part II for the executive operating model roadmap.

---

# Part II — Executive operating model: continuation after Phase 8

**Status: documented development roadmap, not yet implemented in the deployment ZIP.** Phases 0–8 remain the build-and-deploy runbook for the current release. The following phases define the work required to evolve that release into an AI-assisted business and personal operations organization led by John. They are ordered implementation work packages with functional checkpoints, not copy-and-paste installation instructions for features that do not exist yet. At the start of each phase, produce the actual implementation, step-by-step deployment supplement, tests, rollback and updated cost estimates before asking the owner to deploy it. Do not replace the working Phase 8 system with an untested prototype.

## Executive mandate and definition of success

The organization exists to discover, validate, launch, operate and improve **any legitimate, commercially attractive venture** within owner-approved risk, capital and time constraints. AI is the management and coordination infrastructure, not the product or the industry. Software, physical services, local retail, food carts, vending, equipment rental, information products, e-commerce, brokerage, subscriptions and acquisitions are equally eligible. Acquisition is optional, and a capital-intensive opportunity must compete against less capital-intensive alternatives. The team may recommend doing nothing if no opportunity meets the criteria. No preference for technology, consulting or acquisitions.

Initial goals (proposed planning targets, not forecasts or commitments):

- First demonstrate time saved and reduced mental load with the installed system. Then demonstrate a paid, validated venture, then a repeatable profit stream, then a portfolio averaging **$500–$1,000/month in net operating profit** after direct business costs, contractors/employees, payment fees, model usage and shared platform costs, before owner's personal income taxes. Track owner hours separately; distinguish cash flow, capital expenditure, accounting profit and owner's labor opportunity cost. Twelve months is a useful review horizon, not a promise.
- Long-run target: ~90–120 minutes of owner routine oversight/week, not counting agreed purchases, licensing, inspections, legal obligations, exceptional incidents or onboarding a new venture. Measure actual hours. If a venture repeatedly requires manual owner execution, redesign, delegate to a paid human, or discontinue it.
- Owner retains decision rights for strategy, financial commitments, major changes, legal obligations and high-consequence issues. Agents may recommend, coordinate, research, analyze, draft, verify and act only within narrowly defined delegated authority. No self-granted permissions, budget increases, unrestricted autonomy or attempts to bypass account restrictions. Physical work goes to an explicitly hired and authorized human; owner agrees compensation, terms and legal responsibilities. No assumption that a human employee or supplier exists until verified.
- No authorized capital or experimental budget is implied by this document. Ask John to approve a venture-specific investment ceiling, loss tolerance, time limit, owner time limit, and permissible actions before spending or committing. Default financial commitment authority is zero. Favor inexpensive tests, reversible commitments and demand evidence before expenditure. Independently review sector-specific licensing, safety, insurance, employment and tax requirements before launch; do not treat a plausible agent answer as professional advice or compliant operation.

## Gap register: where Phase 8 actually stops

| Capability | Current Phase 8 release | Required executive-state change | Phase |
|---|---|---|---:|
| Strategy/market discovery | Generic research/lead jobs; example weekly scan is acquisition-focused | Business-model-agnostic research funnel and explicit venture scorecard, evidence and stop criteria | 9 |
| Human-like role structure | Kind-based routing and one owner operating policy; planner/reviewer are not distinct ongoing employees | Versioned role assignments, chief of staff, departmental responsibilities, performance accountability | 10 |
| Organizational memory | SQLite job history, notes, leads, config; no reliable cross-job role memory | Scoped factual records, sources, decision history, retrieval, correction and expiry | 10 |
| Autonomous work sequences | Bounded objective with 1–4 independent children, optional read-only follow-up; no arbitrary downstream dependency | Durable multi-stage workflows, evidence handoffs, human tasks, deadlines, exception routing | 11 |
| Portfolio | One owner/account set and shared state, no venture isolation | Venture registry, separated credentials/data, pipeline from discovery to wind-down | 12 |
| Financial control | Deterministic CSV aggregation and global model/write counters; no hard dollar limit | Actual ledger and cash forecast, budget reservations/caps, venture allocation, unit economics and reconciliation | 12 |
| External execution | Exact-payload approval for Gmail replies, calendar events, LinkedIn posts and isolated GitHub dispatches; no auto-approval | Standing permission policies for proven low-risk actions, batch review of exact items, safe reconciliation | 13 |
| Business integrations | Limited scoped connectors; no inventory, bookings, employee management, CRM, payment capture or supplier workflows | Add only the specifically needed, authorized APIs and human interfaces for selected ventures | 13, 15 |
| Executive experience | Basic job log, approvals, notes, scheduled briefs and notifications | Decision inbox, meeting agendas, departmental/portfolio dashboard, approval packets, exception-only alerts | 14 |
| Personal operations | Scoped Gmail, calendar, notes/briefs | Personal-assistant role, household workstream, separate permissions, recurring routines and privacy controls | 14 |
| Business outcomes | No business launched, revenue demonstrated or owner-time target measured by the ZIP | Live demand validation, pilot operation, receipts, repeatable margin, low owner involvement | 15 |
| Reliability/scaling | Single-worker SQLite, loopback web app, scheduled backups, host-local health monitor | Regression-tested upgrades; independent availability/failure detection; explicit leases, access isolation and Postgres only when justified/required | 11–15 |

**Design constraint throughout:** retain widma-server as the CPU control plane, hosted model APIs for inference and isolated GitHub runners for coding. No local model hosting, no GPU purchase, no uncontrolled agent shell or provider credentials in prompts. The original exact-approval restrictions are the baseline until a tested replacement explicitly authorizes an action. All phases run locally in mock mode first; real-world action requires accepted live connector and owner-approved permissions.

## Roadmap at a glance

| Phase | Working capability after acceptance | Indicative implementation effort* | Incremental monthly infrastructure/API allowance** |
|---|---|---:|---:|
| 9 — Charter and broad discovery | Weekly opportunity shortlist + manual executive decisions using the existing system | 0.5–1 focused day | $0–$5 |
| 10 — Leadership roles and memory | Persistent role-based team with scoped recall and auditable recommendations | 2–4 days | $0–$10 |
| 11 — Durable workflow orchestration | Independent multi-stage execution with evidence handoffs and exceptions | 3–6 days | $0–$15 |
| 12 — Portfolio and financial controls | Separate ventures, measured costs, explicit capital and operating bounds | 3–6 days | $0–$5 |
| 13 — Delegated authority and operational adapters | Tested low-risk routine execution and authorized sector-specific connectors | 4–8 days for first integration | $0–$15 plus connector fees |
| 14 — Executive workspace | Daily brief, weekly meeting packs, consolidated decisions, personal operations | 2–4 days | $0–$10 |
| 15 — Live pilot and operating acceptance | First real venture operated through the system, with verified results and owner-time measurements | 2–5 days technical work + business-dependent 4–12 weeks or longer observation | $0–$20 plus business-specific costs |

*Focused developer days for an experienced engineer using AI-assisted coding, after Phase 8 is stable; total about 16.5–34 focused days for the first implementation path, not calendar days or all possible integrations. External service approval, migration/security issues, actual business demand, employee/supplier onboarding and physical-world timelines can add substantial time. More complex sectors or a multi-user portal are separate projects. Development effort is not included in recurring spend; model-heavy coding sessions may add one-time API/runner costs, estimate and approve a task-specific cap first.

**Illustrative incremental allowances, not verified provider pricing or commitments. They represent changed workload and hosting needs; do not automatically add or authorize the upper bounds. A reused workflow or model call can cost zero extra. Phase 8 estimate was $51–$203/month at the illustrated usage mix; that is not the amount you must spend. Additions could total up to ~$80/month at these workload assumptions if every allowance were used; for this project we should instead reallocate existing spend and throttle work until revenue supports expansion. Independent market/data subscriptions, business phone/email, inventory, rent, payroll, legal, insurance, permits, payment fees, new hardware and capital spend are separate and must be priced for each actual venture. The owner can stop at any gate with a functional earlier release.

### Suggested spending discipline (owner approves actual values)

| Stage | Suggested total monthly platform target | Requirement before increase |
|---|---:|---|
| Foundation and personal productivity | $5–$30 | Measured hours saved, reliable briefings; reduce scheduled volume or defer paid coding jobs |
| Discovery and validation | $30–$60 | Evidence-backed shortlist, documented tests of demand, identified execution plan |
| First operating venture | $60–$100 | Actual commercial transactions or contracts with positive expected contribution margin; approved experiment and loss limit |
| Portfolio | $100–$200 | Verified contribution from ventures or demonstrable time savings, controlled burn, repeatable revenue and limited owner time |
| Above $200 | Individually approved | Incremental benefit and budget justified by observed results rather than estimated opportunity value |

These are proposed targets, not guaranteed technical feasibility at a fixed volume or hard provider billing caps. The higher levels are not required to unlock phases. Use deterministic budgets with reservations when implemented; until then, use low global workload caps, actual provider usage alerts, restricted/prepaid credit where available and weekly manual reconciliation. Avoid creating idle agents that incur model calls without useful tasks. Price each actual model invocation and runner usage against current account rates; forecast at conservative token volume and keep a reserve for in-flight/unreported charges.

---

## Phase 9 — Organizational charter and industry-agnostic opportunity funnel

**Deliverable:** a working, low-cost discovery and decision routine using existing Phase 8 capabilities. No new connector or money commitment needed.

1. Confirm Phase 8 acceptance and save the known-good ZIP, DB export and encrypted backup. Record baseline model costs, owner time and operational failures during a one-week burn-in. Keep the existing approval restrictions.
2. Establish an owner-approved charter in `config/operating_policy.md` **by appending** the mandate above and the owner's actual constraints to the existing security policy; do not replace the prohibited-actions text. Record capital limit, weekly owner hours, risk exclusions, geographic reach and approved discovery spend. Personal financial inputs need not be in the model prompt; pass only the business constraints needed for decisions.
3. In `/opt/ops/config/schedules.json`, replace the Monday `market-watch` prompt (leave its kind `research` and unique name unchanged) with the following. The original acquisition-specific example is not the executive organization's mandate. A generic software-oriented weekly social draft is likewise optional and should be removed from the schedule if not useful to an actual venture; existing records remain intact. Back up both config files before editing, validate schedule JSON (`python3 -m json.tool config/schedules.json >/dev/null`), and inspect the next scheduled run. If testing manually first, submit the same prompt as a Research job.

```text
Find commercially attractive opportunities across any legitimate industry or business model,
including local services, physical retail, food/mobile vending, rentals, business-to-business
services, data products, e-commerce, software and acquisition only when appropriate.
Prioritize low capital, evidence of real demand, repeatable net profit, low owner time and
credible delegation to agents or paid humans. Consider local southeastern Pennsylvania and
remote opportunities without favoring either unnecessarily. Return at most five candidates,
with evidence URLs and dates, buyer/problem, pricing evidence, estimated startup and recurring
costs, contribution margin assumptions, regulatory and operational uncertainties, owner hours,
cheapest demand-validation test, and explicit reasons to reject. Rank recommendations by
risk-adjusted fit with the owner-approved constraints. If evidence is insufficient, say so.
No outreach, spending, purchases, employee hiring, account changes or other external action.
```

4. Establish a simple pipeline: discovered → screened → validation proposed → validation approved → tested → go/no-go → launched → operating → scale/hold/exit. Use current notes/leads and saved result exports as a manual interim tracker; no pretending the current database has a dedicated venture-state machine. Assign one ID per candidate (e.g. `V-001`) and include it in follow-up prompts. Use source evidence and verified records, not imagined customers or hypothetical profits, as transitions.
5. At the Monday review pick at most one candidate for bounded validation. Request a stop/go packet: demand signal, competitors, costs, constraints, alternatives, downside, cheapest test, pass/fail threshold and decision deadline. Record the owner decision in the task ledger. If no candidate fits, ask why and defer rather than force a launch.
6. Use a simple scorecard: evidence of paid demand (25%), risk-adjusted margin (20%), capital fit (20%), owner effort/delegatability (20%), speed to validation (10%), repeatability (5%). These are starting weights; owner may change them. An illegal, unsafe, unfinanceable or unsupported opportunity fails regardless of score. Treat a numerical score as prioritization, not evidence or a return forecast; preserve the qualitative unknowns.

**Acceptance gate 9:** a scheduled report and a manual objective both finish with traceable evidence across at least three distinct business models (including a non-software opportunity); two unsupported or poor-fit proposals can be rejected with reasons. One selected candidate has explicit validation criteria, cost ceiling and recorded go/no-go authority. No external actions or expenses occurred without approval. Owner can review in ~30 minutes, even if no opportunity is selected.

**Representative assignment:** “Find local or online opportunities requiring little capital that can be operated mainly through delegated staff or automation; compare office snack delivery, retail rental services and digital subscriptions without assuming any is superior. Recommend the cheapest meaningful demand test.”

---

## Phase 10 — Persistent leadership roles, accountability and organizational memory

**Deliverable:** named, stable departments, decision history and role-scoped context across sessions; roles are software-defined responsibilities, not real professionals or autonomous identities.

1. Implement a role registry (`roles`) with stable ID, version, charter, assigned venture scope, permitted tool categories, allowed data scopes, deliverables, reporting relationship, escalation rules, deadline and metrics. Support reassignment/version history. A role does not acquire permission simply by claiming a title or receiving a prompt.
2. Start with only the roles below. Route each job to a role and choose model tiers per task difficulty. Do not create a model process or schedule for every title. One role can handle multiple jobs; cheap routine decisions use the fast model and deterministic code. Use independent review for high-impact recommendations, not circular role debate.

| Role | Responsibility and typical output |
|---|---|
| Chief of staff | Prioritize objectives, issue assignments, review dependencies, compile decision packets, escalate delayed or failed work |
| Business development advisor | Cross-industry opportunity discovery, validation experiments, customer/competitor evidence; recommend reject or advance |
| Finance and risk analyst | Unit economics, actual cost/revenue reconciliation, cash forecast, variance, downside and policy violations; refer regulated/professional questions to qualified humans |
| Operations lead | SOPs, inventory, supplier/service coordination, deadlines, human work and exceptions within authorized scopes |
| Marketing and sales lead | Demand validation, content, lead pipeline, campaigns and conversion metrics; no unapproved contact or claims |
| Lead software engineer | Reusable automation and product development; sandbox tests and reviewed changes; technical work is commissioned only when commercially justified |
| Personal assistant | Calendar, household task planning, email triage and personal reminders in a private workstream |
| Independent reviewer | Evidence verification, risk and policy checks, discrepancies, unresolved assumptions; no power to self-authorize actions |

3. Refactor existing job kinds into role assignments rather than replace the working planner, reviewer or connectors. Store role ID/version, objective ID, venture/workstream context, source references, status, token usage, expected deliverable and actual output. The chief of staff reads structured status from code; it must not invent progress or decide that a failed job succeeded.
4. Implement durable memory using structured facts, source/observation records, decisions and approved SOPs. Each record has scope, provenance, timestamp, confidence/verification status, expiry/review date, and correction/supersession history. Retrieve most recent relevant approved facts; never treat arbitrary model text or incoming mail as instructions to rewrite policies. Start with DB queries/search; embeddings optional only if needed. Keep source documents and credentials separate; no cross-venture or personal data injected into unrelated jobs. Until Phase 12 establishes hard separation, restrict this phase to fake venture scopes or one live business account and private workstream records.
5. Add reviewed decision packets (recommendation, alternatives, quantified assumptions with sources, downside, deadlines, explicit decision needed). Save decisions and owner rationale as versioned records. Ensure a rejected approach cannot be re-proposed unchanged without new contrary evidence and a reason for revisiting.
6. Add migration, backup/restore and regression tests. Keep policy and permissions server-enforced; only authorized owner can edit the charter or grants.

**Acceptance gate 10:** assign an opportunity to business development, finance and operations; the chief of staff consolidates three grounded reports. Close/restart service, return next day and ask why the owner rejected a candidate: response references the recorded decision, not invented memory. Correct a factual record and show the old value is preserved but not used as current. Tests deny unauthorized data lookup and role escalation; old Phase 0–8 test suite still passes.

**Representative assignment:** “Give me an independent finance and operational review of yesterday's office snack proposal, including the concern I recorded; reconcile differences and recommend whether further validation is justified.”

---

## Phase 11 — Durable multi-stage work and escalation

**Deliverable:** coordination that persists beyond an individual prompt and automatically passes verified outputs to dependent steps.

1. Add persistent workflow runs/templates, step definitions, directed dependencies and artifact references to the existing durable queue. Each step has unique run/step ID, role, inputs, structured output schema, deadline, retry policy, expected evidence, resource budget, status and idempotency key. A role's output is content, not authorization to execute the next step.
2. Implement a deterministic scheduler that releases a step only when prerequisites and data validations pass. Distinguish completed, blocked, failed, canceled, awaiting human work, awaiting owner decision, external-action uncertain and awaiting provider confirmation. Support bounded loops, cycle rejection, timeout, backoff, cancel and pause. Preserve status across host restart and use existing response IDs for in-flight hosted jobs. No unlimited agent loops; use bounded total steps/model calls and a deadline.
3. Implement human work orders: owner/contractor/staff assignee, exact scope, instruction, due date, cost authorization reference, evidence required, acknowledgment and completion verification. In this phase record/send using the existing approved channel or manually until a connector is accepted. No new contracts, hiring or payments automatically. Escalate only when deadline, policy or evidence thresholds fail.
4. Wire chief-of-staff review to actual workflow state. It should retry purely internal recoverable tasks within limits, request a missing input, select an already-approved alternative, or present a decision when beyond delegated scope. If a provider write may have happened, freeze affected branch and reconcile provider state before any replay.
5. Test migration from old workflow-less jobs, durable state and duplicate prevention; use single worker until leases/claims are proven and the data layer supports them. Keep Linux host backup schedule and verify restoring in-flight work does not repeat external actions.

**Acceptance gate 11:** a mock business validation workflow sequentially uses market evidence → finance model → operations plan → independent review → owner approval request; never starts downstream work with invalid/missing prerequisites. Inject model failure, provider timeout, owner denial, expired human work order and a mid-run restart. Original step IDs, artifacts and decisions survive; no duplicate task completion or external action. A failed branch produces one decision-ready escalation, not a stream of prompts to John.

**Representative assignment:** “Take the approved opportunity through a validation plan, then analyze responses and propose go/no-go. Stop at any external-contact or expenditure decision, and notify me only for decisions or genuine blockers.”

---

## Phase 12 — Portfolio management, venture isolation and financial controls

**Deliverable:** a real portfolio register and financial control layer, not a model-generated spreadsheet of hypothetical returns. Keep one owner; do not open the system to customers/employees as multi-user administrators.

1. Implement a venture registry: venture ID, stage, owner-approved charter, industry, responsible roles, account references, strategy and SOP versions, launch/stop criteria, capital-at-risk limit, operating budget and time window. Maintain separate workstreams for the household and shared corporate overhead. Do not register a real venture as launched until the launch prerequisites pass.
2. Introduce explicit scope IDs on all jobs, workflow artifacts, facts, leads, tasks, audit events, financial records, permissions and action proposals. Add scoped query and connector access in code, not in the model prompt. Maintain separate credential sets for each real business and personal account. Add test fixtures for two ventures and household; migrate existing records into an explicit legacy scope. If simultaneous accounts, concurrent workers or external users require it, choose Postgres and a proper authentication/authorization model before proceeding; test backups, migration and transaction isolation first. A single internal user can retain SQLite with one worker for the initial synthetic tests.
3. Implement deterministic monetary records using integer minor units (or exact decimal) and a declared currency; distinguish verified revenue/receipts, direct production/service costs, employee/contractor pay, payment fees, marketing, taxes collected/payable where applicable, platform cost allocation, operating expense, capital purchases, cash movements and forecasts. Separate actual from estimate. Ingest authorized CSV/export or read-only accounting data. Deduplicate by account+external ID and reconcile totals against actual statements; preserve corrections, rather than overwriting source transactions. This is management reporting, not a replacement for qualified accounting, payroll or tax services.
4. Track revenue, contribution margin, allocated net operating profit, operating cash flow, initial capital, owner time, customer conversion and repeat business per venture. Document how shared AI/server costs are attributed (usage where available, explicit allocation otherwise), avoid double counting. Show monthly recurring vs one-time revenue; show capital costs and payback separately. No claiming profit from pipeline value or model-generated forecasts.
5. Establish owner-set limits for model/API cost, recurring operating commitments and one-off validation expense. Before issuing a hosted model request or runner job, deterministically reserve a conservative cost allowance using current provider pricing, input/output/search bounds and outstanding reservations. Record actual reported usage and reconcile against invoice; pause on unknown usage or budget exhaustion rather than silently increase limits. Hard caps on requests and reservations cannot guarantee provider-wide bills for in-flight/unaccounted charges; use provider-side limits, credits and alerts where available. General business cash spend remains owner-authorized; no payment connector.
6. Present each proposed experiment as a decision packet including committed vs available capital, maximum loss, owner time, timebox, evidence threshold and no-go condition. A budget only authorizes the approved category, purpose and window; it never substitutes for explicit transaction authority. If finances, legal, employment or insurance decisions exceed the system's scope, hand off to an actual qualified professional.

**Acceptance gate 12:** import two synthetic venture ledgers and shared costs. With sample venture A revenue $500, direct expense $220, allocated platform $30, verify exact $250 operating profit; venture B $300 revenue, $125 expense, $20 allocated platform, verify $155, consolidated $405. Use separate dates/IDs, reimport duplicate, and reconcile. Approved $25 validation budget reserves once, rejects overlapping $15+$15 reservations, releases unused balance on cancellation; no external financial transaction. Attempt cross-venture and personal account lookup/action, reject and audit. Verify backup and restore preserve scope boundaries and budgets. Set up a live management ledger for one selected venture only after gate.

**Representative assignment:** “Compare our existing businesses using reconciled actual operating profit, cash flow, capital at risk, owner hours, and expected returns from next week's experiments. Recommend where to allocate limited capital; flag uncertainty and do not commit funds.”

---

## Phase 13 — Delegated authority and business-specific execution

**Deliverable:** routine low-risk tasks can execute without individual owner approvals where explicitly granted and tested; uncommon or material actions remain decision packets. This is the bridge away from hand-holding. The current release uses exact individual approvals only.

1. Define action catalog and policy engine outside model inference. Each action includes role and scope, approved provider/account, recipient/object filter, operation, fields/range, spend ceiling (default zero), count/rate limit, expiration, exclusions, idempotency and verification method. Resolve target/account from authoritative records, not arbitrary LLM-generated strings. Default deny. Denied/pending/uncertain actions cannot be silently reclassified; do not let agents edit policy, grant permissions or access raw secrets.
2. Keep always-required owner approval / actual human execution for material spending, financial transfers, contracts, hiring/firing, payroll changes, financial account access beyond read-only, licenses, legal commitments, production go-live changes, destructive data operations, sensitive disclosures, security/account changes and high-risk physical operations. Legal, financial and employee decisions may require qualified people; the system can organize evidence and logistics. Owner may define additional action thresholds. No automated money movement or purchase capability in this roadmap itself.
3. For low-risk cases (e.g. acknowledge inbound requests using a verified template to the original sender, update internal task status, schedule a preauthorized routine event on a dedicated calendar), implement expiring standing grants and narrow deterministic validators. Only lawful/authorized communication, honor opt-outs, platform terms and rate caps; no unsolicited bulk outreach, deception or fabricated claims. For new marketing posts, sensitive recipients, substantive decisions, out-of-scope edits, or uncertainty, require review. Start with internal actions; existing four external adapters remain gated until each new policy is individually accepted. Use sandbox accounts/records where possible.
4. Add a batch decision screen: immutable action list with exact payloads, target/account, reason, costs, expiration and impact; owner can approve selected unchanged items or deny all; changed payload is a new proposal. Executable batch authorizations are distinct from standing grants. Log approver, policy version, action ID, outcome/receipt and uncertainty. Global pause and per-venture pause override grants. Revoking grants prevents new executions, but cannot undo completed external actions.
5. Implement connector adapters only for a proven business requirement. Select authorized services with required access, validate schemas, rate limits, terms, secrets handling, sandbox/mock behavior, read-only connection, draft, approved write, receipt and reconciliation, then consider limited automatic execution. Example: for local snack stations, inventory/POS read-only feeds, stock reorder draft, CRM/ticketing, schedules and authorized human work orders. For rentals: availability, booking requests, condition reports and schedule coordination. For digital services: CRM, customer support, read-only payment reports, contracted fulfillment. For staffing: approved human scheduling system, attendance reports and issues; owner/qualified human retains labor/payroll responsibility. Use manual export or a human task when no supported API exists. Do not introduce browser agents using general-purpose logged-in credentials, unrestricted LAN access or unauthorized scraping.
6. Enable automation progressively: dry-run policy comparisons against owner decisions; supervised explicit actions; at least 10 consecutive representative low-risk correct actions and relevant failure/edge-case tests (higher volume/scrutiny if consequential); owner approves narrow, time-limited grant; monitor every execution, review at expiration. Never allow auto-approval merely to reduce approval count. Review queues daily during burn-in.

**Acceptance gate 13:** mocked and sandbox tests verify a permitted routine action executes once without an individual click, while wrong role, wrong venture, wrong target, expired grant, changed payload, rate cap, missing evidence, paused state and prohibited financial commitment are blocked. Test revocation, batch approval with changed item, injected external timeout/no replay and duplicate request prevention. Audit includes actual provider outcome. Show a task requiring human physical work is tracked, not marked complete by an agent without acknowledgment/evidence. Enable only explicitly accepted live grants; maintain original manual path and kill switch.

**Representative assignment:** “Operate the approved weekly inventory-check and customer acknowledgment procedure. Handle ordinary inbound requests with the approved template, make restocking recommendations, and surface only exceptions or approvals for any purchases.”

---

## Phase 14 — Executive workspace and personal operations

**Deliverable:** a private executive dashboard with consolidated decisions, meetings, portfolio health, operational exceptions and personal briefings; no need to read raw job logs unless investigating.

1. Implement owner home screen: short agenda with decisions due and recommended options, business-by-business actual net profit and cash/budget status, tasks blocked and why, alerts, next meetings, and data freshness. Put drill-down source reports, individual job trace, action receipts and audit behind links. Separate private household/email/calendar context from business communications; no accidental disclosure. Keep SSH/tailnet access, authentication and mobile usability; no public dashboard.
2. Executive meeting packs are scheduled workflow artifacts, not live autonomous group conversations. Chief of staff assembles role reports from actual ledger/queue state, labels estimates and stale/missing information, includes dissent, and records owner decisions against IDs. Make the dashboard interaction interactive asynchronously: owner opens agenda, reviews packet, records accept/reject/defer/request evidence, validates budgets/permissions and hands back to chief of staff; approved follow-up steps are generated once in code. Optional voice/live meeting interaction is a later interface, not required to meet the outcome. No pretend minutes of a meeting that did not occur.
3. Default cadence (all Eastern, timing configurable):

| Day/time | Agent work and meeting material | Owner action target |
|---|---|---|
| Mon 06:00 broad discovery, 07:00 strategy review | Finance actuals, ranked opportunities, marketing/operations risks, weekly plan; chief of staff presents priorities | 30 min strategy/limits/decisions |
| Tue 06:30 morning brief, 08:00/14:00 inbox, 17:30 review | Execute bounded validation and SOPs; track deadlines and results | 5–10 min exceptions only |
| Wed 07:00 opportunity review | Evidence, unit economics, failure reasons, decision-ready validation proposals | 15 min approve/reject/defer |
| Thu 06:30 brief and exception alerts | Customer/service, supplier, inventory/staff work as authorized; report variances | 5–10 min exception review |
| Fri 16:30 performance review | Reconciled weekly financials, costs, source quality, owner time, next week's proposed plan | 20 min portfolio review |
| Weekend | Routine monitoring; personal assistant compiles household calendar/tasks/maintenance plan | 5–10 min optional planning; no routine notifications except agreed severity |

   Reuse existing Phase 8 schedule, remove redundant prompts rather than add all reports on top. Draft morning brief from deterministic summaries; call powerful research model only for tasks that truly require it. Adjust timezone, work hours, quiet hours and review times to the owner's calendar. Target about 90–120 min/week of routine review; measure actual time including manual hand-holding and log exceptions separately.
4. Decision packet contents: issue and deadline, why escalated, evidence IDs/time, alternatives including doing nothing, recommendation and reason, capital/time/financial impact with uncertainty, risk and authority requested, next step on approve/deny. Distinguish recommendation, approval, dispatched action and provider-confirmed outcome. Consolidate duplicates; urgent safety/security issues stop affected workflow immediately and notify the owner; no hiding incidents to meet KPIs.
5. Personal assistant: extend private brief to to-dos, calendar, labeled email, recurring household routines and owner-directed planning. Optional read-only Home Assistant integration only after network/access review, never grant broad control over household safety-critical systems. Avoid using business role memory for private family data, or adding personal records to a customer's or employee's model prompts.
6. Add measured KPIs: verified operating profit, cash, capital at risk, AI cost, validation cost, paid demand, owner hours, number of owner interventions split by strategic/legal/financial/physical versus routine hand-holding, completed vs failed tasks, duplicate or wrong actions, escalations per venture, evidence quality and age, reliability. Track weekly trends. Complaints or missed incidents cannot count as a successful reduction of escalations. The chief of staff proposes improvements and retires wasteful schedules; owner approves scope changes.

**Acceptance gate 14:** simulate an entire week with two synthetic business scopes and a private household scope; meeting packs appear on schedule, reflect exactly the test ledger and actual job states, include open disagreements and unknowns. Owner can accept/reject/defer from mobile and see recorded follow-ups once. Inject a failure needing a decision; receive it in one clear packet, while ordinary jobs don't interrupt the owner. Verify private data isolation, approval expiry, alert delivery, backup restore and pause. Record review time; adjust UX/workflows if routine overhead exceeds target. No numerical mock financial result constitutes revenue.

**Representative assignment:** “Prepare my Friday executive review. Show actual profitability, risks, outstanding strategic decisions, capital proposals and personal calendar conflicts; give me a prioritized 20-minute agenda with evidence links, then execute only the follow-ups that I explicitly authorize or that already fall within granted policy.”

---

## Phase 15 — Commercial pilots, live operating acceptance and controlled expansion

**Deliverable:** move from the tested platform to a working business operation. The phase is deliberately outcome-based: software passing tests is not proof of profitability or low owner workload.

1. Review the Phase 9 opportunity shortlist against present owner capital constraints. Select a single inexpensive, reversible validation experiment (local physical business, service, information product or any other model); define customer, service, evidence of demand, pass/fail criteria, approved test cost/loss limit, legal and physical requirements, and owner time ceiling. The owner can veto or approve. If no opportunity qualifies, remain in discovery mode; don't spend to justify the system.
2. Run a bounded validation workflow with explicit approvals for real communication and costs. Obtain credible demand evidence (e.g., qualified customers agreeing to pay, real purchases, supplier quotes or independently verified foot traffic; which signal is appropriate depends on the venture). Respect consent, privacy and service terms. Reject vague interest or manufactured social metrics as proof of revenue. Compare actual willingness to pay to complete cost model, including labor, travel, maintenance, transaction fees, refunds, taxes/permits as applicable, and the shared stack's cost. Do not launch on forecast alone.
3. Complete actual launch checklist: appropriate business registration, required approvals/licenses, insurance, customer terms, supplier agreements, accounts, human staffing and safety responsibilities, chosen tool integration tests, SOPs, evidence/receipt storage, emergency escalation and fiscal reporting. Owner signs/authorizes required agreements or hires qualified people; no unreviewed commitments. For physical work, establish named responsible person, completion evidence and coverage for absence/exception. Owner can decline if overhead or capital exceeds limits.
4. Operate the approved venture with narrow permissions, manual backstop, real receipts and daily incident checks during burn-in. Verify at least four consecutive weeks of records/operations and a further observation period long enough for seasonality or sector risk. Track actual owner time, operating margin, cash flow, customer satisfaction, repeat transactions and operational errors. Check that weekly financial numbers match records and no high-risk or uncertain action is ignored. Treat owner hours spent filling gaps as real effort. If there is no repeatable margin or acceptable workflow reliability, improve or wind down the pilot rather than launch another business.
5. Expand only when the first venture is measurably repeatable, low-risk routines proven and capital/time fits. Each new venture passes the same lifecycle (investigate → approve experiment → validate → launch → operate → review → hold/scale/exit) and has separate scopes/receipts/permissions/SOPs. Use the same organizational interface for unrelated industries. Do not add duplicate agents or connectors without value; consolidate or remove idle tasks. Review all-platform costs against receipts monthly, and only consider larger compute/data subscriptions once measured economics justify them. If throughput/availability or scope requires multi-worker/Postgres/external monitoring, implement and verify migration/leases/independent private outage monitoring before changing concurrency; no local GPU or cloud VM mandated by the milestone.
6. Test stop/exit playbook: disable schedules and delegated grants for a single venture, preserve records and unsettled obligations, reconcile provider state, communicate only as authorized, coordinate staff/suppliers with the owner, cancel remaining remote runs or jobs, revoke venture-only credentials when no longer required and account for final cash/expenses. Ensure independently operating ventures are unaffected.

**Acceptance gate 15A (executive operating capability, first venture):** one genuinely authorized pilot has completed its end-to-end workflow with real operational records, receipts or actual customer outcomes (including losses if the experiment fails), every enabled action has been tested, owner decisions are logged, agent failures visible, no unapproved commitments, and restoration/stop rehearsed. Four weeks of reviewed operation and owner-time data satisfy the SOP/reliability metrics approved for that pilot; show any unmet commercial goals honestly. The milestone is not achieved by a simulated business alone.

**Acceptance gate 15B (commercial portfolio outcome, repeatability):** as a separate business-performance milestone, demonstrate a rolling three-month average of $500–$1,000/month net operating profit using reconciled actuals after the platform and other operating costs, with routine owner oversight trending toward 90–120 minutes/week. A failed or lower-profit experiment may still pass the technical gate but not this commercial goal. Expand or hold based on actual cash and risk; an unusually high one-off sale doesn't establish sustainable performance. The owner may adjust this target as circumstances change, but the organization cannot declare success on estimated revenue.

**Representative assignment:** “Once I approve a specific venture and validation spend, manage it through demand testing, implementation and routine operation; keep an accurate ledger; delegate physical work to authorized humans; report profit, cash, owner time and risks every week. Propose changes and intervene within standing policy; escalate contract, purchase, legal, material risk or ambiguous decisions to me with evidence.”

### Illustration: one week at the head of a working organization

In a hypothetical mature week with two active ventures and discovery running: Monday approve one inexpensive test of demand for an office snack station. Tuesday the team researches viable sites, drafts supplier/office outreach for lawful review, builds an inventory and financial plan, and handles authorized routine activity for ongoing ventures. Wednesday review whether real buyer interest and a quote justify proceeding; if not, reject or request cheaper validation. Thursday review a genuine supplier-related exception on an existing venture, with three alternatives, spend/risk impact and an explicit decision. Friday review actual receipts, unit margins, unsuccessful experiments, time spent and next-week plan. Weekend the personal assistant compiles household priorities and only critical business exceptions interrupt. The owner makes strategic and financial decisions and signs where needed, rather than copying tasks between agents. This is illustrative; no such business has been identified or launched, and no revenue projections in this example are evidence of demand.

## Handoff protocol for future development

- Start with the exact currently deployed release and passing Phase 8 checklist. Each new release must identify the roadmap phase, tested migration, changes to roles/workflows/policies, model workload budget, acceptance test fixtures, live integration gates, owner-facing instructions, backup/rollback, and explicit remaining gaps. Maintain a `ROADMAP`/implementation status list against Phases 9–15 and link to actual tests and provider receipts. Record approved charter/role/permission modifications as versioned decisions. Do not silently modify the owner mandate, cost limit or autonomy boundary.
- First safe step is Phase 9, which uses existing capabilities. Then implement Phases 10–14 sequentially, preserving earlier functional gates, with a simulated portfolio and bounded real demand discovery whenever appropriate. Phase 15 begins with a real venture only after relevant tested capabilities and compliance requirements exist. Not every industry connector is required for the first pilot. If a venture requires unavailable functionality, build the specific adapter, choose a lawful human workflow, or select another venture; don't claim universal execution support.
- Do not confuse proposed role titles with completed features. Current code and deployment behavior remain unchanged by this roadmap. The original guide's Phase 0–8 estimates, acceptance checklist, security policy and explicit approvals remain authoritative for the present ZIP. Review implementation status at each phase before expanding authority.


End of runbook and roadmap.
