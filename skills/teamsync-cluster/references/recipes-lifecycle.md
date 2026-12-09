# Lifecycle recipes: first install from PyPI, install, upgrade, adopt, backup and restore

Each recipe says when it applies, what must be true first, the commands in order (read-only step first), what "done" looks like and where to read more. A command block lists alternatives separated by comments: run only the part that matches the site. `/opt/teamsync` is the kit root and `/opt/teamsync-next` a newly extracted kit; substitute the real folders. Options live in the generated [reference](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/), not here. The [hard invariants](../SKILL.md#hard-invariants) apply to every step: preview first, ask before the real step, no secrets on argv, no hand edits.

## First install from PyPI

**When.** No kit on disk yet and the operator holds a TeamSync licence key. The PyPI package `teamsync-cluster` is only the downloader: `fetch` redeems the key, downloads the signed kit, checks the GnuPG signature, every SHA-256 and the offline licence, and only then unpacks it. The kit it returns is installed with the [Install](#install) recipe from the kit root; no part of the site exists before that.

**Before.** One computer with Internet access (Ubuntu 24.04, Python 3.8 or newer, GnuPG); the install hosts can stay offline. Ask for the target CPU architecture (`uname -m`: `x86_64` is `amd64`, `aarch64` is `arm64`) and whether the key is a latest-channel key or pinned to a release (`--version vX.Y.Z`). Behind a company proxy the operator runs `export HTTPS_PROXY=http://PROXY:PORT` in the same shell first, and a TLS-inspecting proxy's root CA must be in that computer's trust store, otherwise `fetch` stops at an untrusted-certificate message and redeems nothing. The operator keeps the one-line key in a 0600 file made with a hidden prompt (INSTALL.md, Credential files), or types it at the hidden prompt of `fetch`: you never read it and never put `--license KEY` on a command line. Use the virtual environment below; Ubuntu 24.04 refuses a system-wide pip, and `sudo pip` or `--break-system-packages` is never the answer.

```bash
# Connected download computer: the downloader in its own virtual environment
sudo apt-get update
sudo apt-get install -y python3 python3-venv gnupg
python3 -m venv "$HOME/teamsync-work/.venv"
. "$HOME/teamsync-work/.venv/bin/activate"
python3 -m pip install --upgrade teamsync-cluster
teamsync-cluster --help
# Ask first: a new --dest redeems the key once (--arch arm64 for arm64 hosts); an interrupted run resumes by rerunning the same line
teamsync-cluster fetch --license-file "$HOME/teamsync-license-key" --arch amd64 --dest "$HOME/teamsync-download"
# Copy the WHOLE destination to each install host (same architecture: no new redemption); IT places its kit/ folder at /opt/teamsync
scp -rp "$HOME/teamsync-download" user@HOST:~/
```

A single host that reaches the Internet and needs the base only can use the downloader's guided installer instead, which downloads and installs in one interactive run. The operator answers every question (licence key at a hidden prompt, company, admin email, site name, the final yes) and nothing is changed before that yes; a licence pinned to an older kit answers `TS-KIT-GUIDED-UNAVAILABLE`, then use the `fetch` route above.

```bash
# Single host, base only (ask first; the operator types the answers)
teamsync-cluster install --lang en
```

**Done when.** `fetch` ends without a refusal and the destination holds `kit/teamsync-cluster`; keep `.teamsync-fetch.json` in the folder (it holds short-lived download links: never paste it). Every install host has its own complete, root-owned copy at the kit root, never extracted over a live install. A refused or interrupted `fetch` is rerun with the same `--dest` (never a new folder, never a deleted one); an HTTP 503 means the signed kit is not published yet, so wait for TeamSync. Then continue with [Install](#install) from that kit root.

**Read more.** [licence](https://teamsync-cluster-docs.pages.dev/guides/licence/), [install](https://teamsync-cluster-docs.pages.dev/guides/install/); reference [`fetch` (downloader)](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#fetch-downloader), [`install` (downloader)](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#install-downloader).

## Install

**When.** No TeamSync on this host yet (no `cluster/cluster.json`, no `system/prod.env`), or a planned node of a new site.

**Before.** The signed kit is verified and extracted in its final root-owned folder ([First install from PyPI](#first-install-from-pypi), [licence guide](https://teamsync-cluster-docs.pages.dev/guides/licence/)), the host is Ubuntu 24.04, and the operator holds the site worksheet: company, admin email, website DNS name, node names and fixed IPs, and for several hosts a verified SSH access file ([CLUSTER-SITE.md](https://teamsync-cluster-docs.pages.dev/CLUSTER-SITE/)). The join-file passphrase is typed by the operator at the hidden prompt (or read from a 0600 `--passphrase-file`). RAM, CPU or disk below the recommendation only warns. Ask which guide the operator follows: the classic `./install.sh` wizard is followed verbatim from [INSTALL.md](https://teamsync-cluster-docs.pages.dev/INSTALL/) and never mixed with the commands below or with a hand-written `docker compose up`; `site deploy` is never mixed with per-host `deploy`.

```bash
cd /opt/teamsync
# One host, base only (guided; rerun the same command to resume)
sudo ./teamsync-cluster install --lang en
# Several hosts, add-ons or layered. Read-only first: the plan (no sudo, writes nothing)
./teamsync-cluster plan --config site.json
# Ask first (IPs, firewall scope, window): one command drives the whole site; leave out --apply-firewall when IT reviews the rules first
sudo ./teamsync-cluster site deploy --config site.json --access-file /root/site-access.json --apply-firewall
sudo ./teamsync-cluster status --no-diagram
sudo ./teamsync-cluster doctor --no-diagram
```

**Done when.** `doctor` prints `Cluster healthy` and the operator signs in as `admin` at `https://WEBSITE/static/web/`. The first password is a 0600 file (`system/.teamsync-deploy-state/admin-password`, or `cluster/admin-password` on HA): tell them where it is, never print it. Take a first backup (below). Before anyone creates chatrooms the company needs a real embedding model, because a fresh kit defaults to `invalid/invalid/0` ([self-hosted models guide](https://teamsync-cluster-docs.pages.dev/guides/ai-models-self-hosted/)).

**Read more.** [install](https://teamsync-cluster-docs.pages.dev/guides/install/), [network-tls](https://teamsync-cluster-docs.pages.dev/guides/network-tls/); reference [`install`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#install), [`plan`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#plan), [`site deploy`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#site-deploy).

## Upgrade

**When.** The operator holds a newer signed kit for the same CPU architecture, fetched to a NEW folder, and a maintenance window. Never extract it over the live install.

**Pick the flow** (CLUSTER.md section 9, MANUAL-UPGRADE.md) after checking for `cluster/cluster.json`. Cluster-managed one-node site: the new kit's `upgrade.sh` against the old `system/`, assessed first. Classic install (no such file): the same `upgrade.sh` without an assessment (`--assess` is refused there). Cluster presets, full HA and `layered`: the new kit's `teamsync-cluster upgrade` from the coordinator with the original `--state-dir`. Legacy node B, node C and legacy Sandbox or Edge single nodes: [MANUAL-UPGRADE.md](https://teamsync-cluster-docs.pages.dev/MANUAL-UPGRADE/), block by block with the operator, asking before each.

**Before.** A fresh off-host backup (below) and the operator's yes; the `--yes` below only follows that yes. A cluster-managed site cannot upgrade without an approved digest: the assessment prints the complete data-update plan and an `approval_digest`, both go to the owner (TeamSync support), and only a digest they approve is passed as `--schema-approval` (a changed site, kit or schema voids it: assess again). On a classic install a paused run prints a code that support approves; only that code is passed as `--confirm-schema`.

```bash
# Cluster-managed one-node site. Read-only assessment from the new kit folder
cd /opt/teamsync-next
sudo ./upgrade.sh --install-dir /opt/teamsync/system --assess
# Ask first; in the window, inside tmux, with the digest the owner approved
sudo ./upgrade.sh --install-dir /opt/teamsync/system --schema-approval DIGEST --yes
# Classic install. There is no preview: ask first; its own checks run before it changes anything
sudo ./upgrade.sh --install-dir /opt/teamsync/system --yes
# Presets, full HA, layered (coordinator). Read-only: assess, then a dry run
sudo /opt/teamsync-next/teamsync-cluster upgrade assess --state-dir /opt/teamsync/cluster --kit /opt/teamsync-next --access-file /root/site-access.json
sudo /opt/teamsync-next/teamsync-cluster upgrade --state-dir /opt/teamsync/cluster --kit /opt/teamsync-next --dry-run --access-file /root/site-access.json
# Ask first, with the approved digest. Presets and full HA always take --maintenance and a mounted off-host target
sudo /opt/teamsync-next/teamsync-cluster upgrade --state-dir /opt/teamsync/cluster --kit /opt/teamsync-next --backup-target /mnt/offhost/teamsync-upgrade-DATE --destination-policy /root/backup-target.json --schema-approval DIGEST --maintenance --yes --passphrase-file /root/site-passphrase --access-file /root/site-access.json
# Layered: the same without --maintenance (one app host at a time); add it only when the assessment says review_required
sudo /opt/teamsync-next/teamsync-cluster upgrade --state-dir /opt/teamsync/cluster --kit /opt/teamsync-next --backup-target /mnt/offhost/teamsync-upgrade-DATE --destination-policy /root/backup-target.json --schema-approval DIGEST --yes --passphrase-file /root/site-passphrase --access-file /root/site-access.json
# Roll back a one-node site (ask first); or use the Undo: line the finished screen printed
cd /opt/teamsync/system
sudo bash scripts/upgrade.sh --rollback
```

**Interrupted.** Rerun the exact same command with `--resume` (same kit, backup target, coordinator, passphrase and digest); on a one-node `upgrade.sh` rerun it as it was. Never delete maintenance markers or run a second deploy. After a cluster upgrade the coordinator starts the room BM25 migration: Ctrl-C pauses it and prints the `rag resume-upgrade` command, `--skip-sparse-migration` defers it.

**Done when.** The run ends with `Update complete: OLD → NEW` (one-node), `Cross-version serial upgrade complete` (presets, full HA) or `Layered upgrade complete`, then `doctor` says `Cluster healthy` (classic site: `./scripts/teamsync.sh doctor`), the operator signs in, chat and a file work, a meeting starts where meetings are enabled. Follow any notice the upgrade printed (for example a `workspace image` command).

**Read more.** [upgrade](https://teamsync-cluster-docs.pages.dev/guides/upgrade/); reference [`upgrade`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#upgrade).

## Adopt

**When.** A hand-built layered site must come under `teamsync-cluster` without a reinstall. Inventory and plan are read-only; `apply` only registers the site (it never stops or changes a container, mount or nginx file); `conform --maintenance` and `rollback` change the site and need the window.

**Before.** A verified SSH access file for every host, the complete licensed candidate kit staged on each host, a fresh off-host backup, and the operator's yes before `apply`, `conform --maintenance` and `rollback`. IT copies `cluster/state/adopt-hmac.key` (0600) to every site host over verified SSH, `inventory` runs on each of them, and the JSON files return to the admin host the same way. Keep every host in the inventory; never delete `cluster/`, the inventory files or the historical `/opt/teamsync-DATE-ARCH` folders.

```bash
cd /opt/teamsync
# Read-only: key, one inventory per host (repeat on each host), offline plan with its findings
sudo ./teamsync-cluster adopt inventory-key --state-dir ./cluster
sudo ./teamsync-cluster adopt inventory --name a1 --hmac-key-file ./cluster/state/adopt-hmac.key --output host-a1.json
./teamsync-cluster adopt plan host-a1.json host-e1.json --output adopted-site.json
# Ask first: registers the site only. Then verify, acknowledge each finding the owner accepted (an open finding blocks upgrade), preflight, preview
sudo ./teamsync-cluster adopt apply --plan adopted-site.json --secrets-from /secure/site-import --node e1 --passphrase-file /secure/cluster-passphrase --yes
sudo ./teamsync-cluster adopt verify --access-file /secure/site-access.json
sudo ./teamsync-cluster adopt acknowledge FINDING_ID --note "Reviewed against the saved inventory"
sudo ./teamsync-cluster adopt preflight --access-file /secure/site-access.json </dev/null
sudo ./teamsync-cluster adopt conform --dry-run --access-file /secure/site-access.json --passphrase-file /secure/cluster-passphrase </dev/null
# Ask first, in the window, with the reviewed confirm_token the maintenance owner saved in a 0600 file
sudo ./teamsync-cluster adopt conform --maintenance --confirm-token-file /secure/adopt-confirm.sha256 --access-file /secure/site-access.json --passphrase-file /secure/cluster-passphrase </dev/null
sudo ./teamsync-cluster adopt verify --access-file /secure/site-access.json
# Undo (needs the saved conform journal): preview, then ask first
sudo ./teamsync-cluster adopt rollback --dry-run --access-file /secure/site-access.json </dev/null
sudo ./teamsync-cluster adopt rollback --maintenance --yes --access-file /secure/site-access.json --passphrase-file /secure/cluster-passphrase </dev/null
```

**Done when.** `adopt verify` passes on every host, no open finding remains, `doctor` is healthy. **Read more.** [adopt](https://teamsync-cluster-docs.pages.dev/guides/adopt/), [CLUSTER.md section 10](https://teamsync-cluster-docs.pages.dev/CLUSTER/#10-adopt-an-existing-site); reference [`adopt plan`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#adopt-plan), [`adopt conform`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#adopt-conform).

## Backup and restore

**When.** Before any upgrade, adopt or restore, and for the daily schedule. Cluster-managed sites use `teamsync-cluster`; a classic `install.sh` site uses `teamsync.sh` and [RECOVERY.md](https://teamsync-cluster-docs.pages.dev/RECOVERY/). The two formats are not interchangeable.

**Before.** An encrypted disk in a different failure domain mounted for the target (the kit and data drives do not count), or an SSH backup server. The recovery passphrase is typed by the operator at the hidden prompt (or read from a 0600 file with `--passphrase-file`, which a run without a terminal needs together with `--yes`); you never see it and the operator stores it offline. `--destination-policy` is the IT-approved 0600 JSON that names and attests the target mount; without it the backup refuses. A restore replaces live data: ask first, and IT must power off or isolate every old node before a whole-site restore (`--fenced`).

```bash
cd /opt/teamsync
# Back up. The first success enables the daily 03:30 online backup, 30 sets kept
sudo ./teamsync-cluster backup --target /mnt/site-backup/first --destination-policy /root/backup-policy.json
sudo systemctl list-timers 'teamsync-backup-*'
# Restore. Read-only preview, then (ask first, old site fenced) the whole-site restore
sudo ./teamsync-cluster restore --backup /mnt/recovery/site-YYYYMMDD --node a1 --scope site --plan --passphrase-file /root/site-recovery-key
sudo ./teamsync-cluster restore --backup /mnt/recovery/site-YYYYMMDD --node a1 --scope site --fenced --yes --passphrase-file /root/site-recovery-key --access-file /root/site-access.json
# Classic site, in system/. Restore without a version only lists the sets; a real restore is "restore VERSION" (ask first)
cd /opt/teamsync/system
./scripts/teamsync.sh backup
./scripts/teamsync.sh restore
```

**Done when.** A backup prints `Online backup COMPLETE` (never add `--maintenance` to the schedule). After a restore `doctor` is healthy, sign-in works and a chat, a file and a recording read back. Never import a whole-site snapshot into a surviving live quorum; one lost member is rejoined or healed natively.

**Read more.** [backup-restore](https://teamsync-cluster-docs.pages.dev/guides/backup-restore/), [CLUSTER.md sections 7 and 8](https://teamsync-cluster-docs.pages.dev/CLUSTER/#7-daily-online-backup); reference [`backup`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#backup), [`restore`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#restore).
