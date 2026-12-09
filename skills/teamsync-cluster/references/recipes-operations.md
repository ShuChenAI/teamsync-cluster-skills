# Operations recipes: diagnose, licence, settings, push relay, captions, workspace image, network scenarios

Each recipe says when it applies, the commands in order (read-only step first), what "done" looks like and where to read more. A command block lists alternatives separated by comments: run only the part that matches the site. `/opt/teamsync` is the kit root; substitute the real folder. Options live in the generated [reference](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/), not here. The [hard invariants](../SKILL.md#hard-invariants) apply to every step: preview first, ask before the real step, no secrets on argv, no hand edits.

## Doctor triage

**When.** Something is wrong, the operator wants a health check, or support asks for facts. Fix the FIRST failed check with the fix command it prints (the refusals are bilingual and name the next step), then rerun in the same folder. A 502 means the backend is not reachable (logs of `backend` and `nginx`); certificate, DNS, clock, firewall and disk lines are for the operator's IT. Never delete volumes, backups, certificates, licence receipts or `cluster/` to clear a message. Read logs yourself and quote only the lines needed, without tokens or passwords. Known refusals and fixes: [CLUSTER.md section 11](https://teamsync-cluster-docs.pages.dev/CLUSTER/#11-common-errors-and-fixes).

```bash
cd /opt/teamsync
# Cluster-managed site: read-only checks
sudo ./teamsync-cluster doctor --no-diagram
sudo ./teamsync-cluster status --json
# Support bundle: private files the operator reviews before they leave the host (empty when the tool refused before loading)
umask 077
sudo ./teamsync-cluster doctor --json > "$HOME/teamsync-doctor.json"
sudo ./teamsync-cluster status --json > "$HOME/teamsync-status.json"
# Classic site (no cluster/): its own checks in system/ (AGENTS.md section 3)
cd /opt/teamsync/system
./scripts/teamsync.sh doctor
docker compose ps
docker compose logs --tail 200 backend
docker compose logs --tail 200 worker
docker compose logs --tail 100 nginx
df -h .
```

**Hand over** the kit version (`components/base.json`, `system/BUILD_INFO.txt`), the two JSON files, the exact non-secret command and refusal text, what was being done and which nodes. Never paste or send: licence key, `.teamsync-fetch.json`, passwords, passphrases, SSH, TLS or CA private keys, `teamsync.join`, `cluster/admin.json`, `cluster/secrets.json`, `prod.env`, `infisical.env`, a full backup.

**Done when.** `doctor` prints `Cluster healthy` (exit 0) or the cause is handed over with the bundle. **Read more.** [troubleshooting](https://teamsync-cluster-docs.pages.dev/guides/troubleshooting/), [operate](https://teamsync-cluster-docs.pages.dev/guides/operate/); reference [`doctor`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#doctor), [`status`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#status).

## Licence and add-ons

**When.** The licence term was extended, or TeamSync added a licensed add-on to the same key. An expired licence still allows `status`, `doctor` and repair of the original configuration; new config, new hosts and new add-ons need a valid one.

**Before.** The key sits in a 0600 file the operator provides (never `--license KEY`). Renewal and a NEW add-on download each use one redemption: ask support that the key has enough left. Carry the new `license.json` to the host on approved media (no network needed) and activate it on every host. Enable an add-on only when the licence, the matching add-on kit and the plan agree; `disable` drains and stops it, `teardown` also removes its generated runtime files and keeps identity, volumes and buckets for a re-enable, and both interrupt users, so ask first.

```bash
# On the connected download computer: renew, then (new add-on only) fetch it for the installed version (see components/base.json)
teamsync-cluster fetch --license-only --kit ./teamsync-download/kit --license-file ./renewal-key
teamsync-cluster fetch --addon external_connectors --version v5.33.77 --arch amd64 --dest ./teamsync-addon-download --license-file ./renewal-key
# On each host (ask first): activate, then check
cd /opt/teamsync
sudo python3 /opt/teamsync/system/scripts/license-gate.py --kit /opt/teamsync --activate --license /media/transfer/license.json
sudo ./teamsync-cluster status
sudo ./teamsync-cluster doctor
# Layered site, from the coordinator (ask first): enable; connectors have a read-only prerequisite check
sudo ./teamsync-cluster site addons enable edge-workers --config site.json --access-file /root/site-access.json
sudo ./teamsync-cluster addon-check --addon external_connectors
# Read-only: does the website's module list still match the installed add-ons? (the tools write it, never you)
cd /opt/teamsync/system
python3 scripts/lib/kit_modules.py check
```

Classic main server: `./scripts/teamsync.sh enable sandbox` or `enable edge-workers` (an add-on that is already on shows its read-only check and asks before re-applying). Never edit `TEAMSYNC_MODULES` or `static/config.json`.

**Done when.** `doctor` is healthy and the add-on's own doctor (see its guide) passes. **Read more.** [licence](https://teamsync-cluster-docs.pages.dev/guides/licence/), [sandbox](https://teamsync-cluster-docs.pages.dev/guides/sandbox/), [edge-workers](https://teamsync-cluster-docs.pages.dev/guides/edge-workers/), [connector](https://teamsync-cluster-docs.pages.dev/guides/connector/); reference [`fetch` (downloader)](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#fetch-downloader), [`site addons`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#site-addons), [`addon-check`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#addon-check).

## Settings

**When.** One backend or worker setting in `prod.env` must change (for example `WORKERS`, `LDAP_ALLOW_PRIVATE_HOSTS`, an SMTP or model value). Run it on the main server, in the `system/` folder that holds `prod.env`. The preview shows `old → new`; a `⚠` means the tool does not know the name, so stop and check spelling and case. The real run recreates `backend` and `worker` (the website is down about 1-2 minutes): ask first and pick a quiet moment.

**Secrets.** A secret (key, password, token, a URL with a login) is given as the NAME only, so the command asks with hidden typing (the operator types it), or the operator writes a one-line 0600 file and you pass `NAME=@FILE`; never `NAME=value`. Names that setup scripts own (`TEAMSYNC_MODULES`, `SANDBOX_*`, `EDGE_WORKERS_*`, `JITSI_*`, `HOST`, root keys, database and MinIO logins) are refused with the command to use instead.

```bash
cd /opt/teamsync/system
# Read-only: every setting (secrets show as "(set, hidden)"), one setting, then the preview
./scripts/teamsync.sh setting show
./scripts/teamsync.sh setting show WORKERS
./scripts/teamsync.sh setting set WORKERS=4 --dry-run
# Ask first: the real change (it backs up prod.env, changes only that line, checks both containers, puts the old file back if the backend does not answer)
./scripts/teamsync.sh setting set WORKERS=4 --yes
# Undo: lists the prod.env.bak-setting-TIME backups, then name one (ask first)
./scripts/teamsync.sh setting restore
# Read-only manifest of every known setting (type, default, who reads it), from the kit root
cd /opt/teamsync
sudo ./teamsync-cluster setting list --domain notifications
sudo ./teamsync-cluster setting describe FCM_NEW_MESSAGE_NOTIFICATIONS
```

Remove a line with `setting unset NAME` (same preview and ask). **Done when.** `setting show NAME` shows the new value (or `(set, hidden)`), no rollback line was printed and `doctor` passes. **Read more.** [settings](https://teamsync-cluster-docs.pages.dev/guides/settings/); reference [`setting`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-sh/#setting), [`setting list`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#setting-list), [`setting describe`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#setting-describe).

## Push relay

**When.** Phone push should go through the TeamSync push relay, or its state must be checked or changed. The site needs outbound HTTPS to the relay. TeamSync staff issue the site key; the kit side prepares the public request and enables the relay with the delivered key file. The request file is public (no secrets): the operator sends it to TeamSync and confirms its fingerprint through the known contact. The key arrives through the vault's one-time share and the operator places it in a 0600 file inside a 0700 directory (or pipes it with `--push-relay-key-file -`); you never open, print or copy it, and the operator removes the handoff copies once the relay reports ready.

```bash
cd /opt/teamsync
# Prepare the public request (no sudo, asks nothing)
./teamsync-cluster config --prepare-push-request site-request.json
# Ask first: enable with the delivered key file; on several hosts add --access-file so every sender host gets it
sudo ./teamsync-cluster config --push-relay on --push-relay-key-file /run/secure/site-push.key
# Read-only: relay state, including effective_company_binding_limit (device slots per company)
sudo ./teamsync-cluster doctor --push-relay
```

Lock-screen text is `--push-content hidden` or `preview`; the per-type switches are `--push-new-message`, `--push-user-tagged` and `--push-ai-response` (`on` or `off`), and `sudo ./teamsync-cluster deploy` on each sender host applies them (ask first). Switch off with `config --push-relay off`. More devices than slots is a site policy that TeamSync support changes. **Done when.** `doctor --push-relay` reports the relay ready. **Read more.** [push-relay](https://teamsync-cluster-docs.pages.dev/guides/push-relay/), [CLUSTER.md](https://teamsync-cluster-docs.pages.dev/CLUSTER/); reference [`config`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#config), [`doctor`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#doctor).

## Meeting captions keys

**When.** Live meeting captions need a provider key (OpenAI or Azure OpenAI), a rotated key, or to be switched off. The key lives on node A (the folder with `prod.env`); node B and recorders never hold one. Meetings work without it, only captions stay off.

**Before.** The operator creates the key file with a hidden prompt (INSTALL.md, Credential files): exactly one non-empty line, mode `0600`, never on argv, never read by you. The command checks the new values with the provider first (a half-second transcription test) and writes nothing if the provider refuses. It then recreates `jitsi-jtran`, `backend` and `worker` (1-2 minutes, running meetings continue): ask first.

```bash
cd /opt/teamsync/system
# Ask first. One provider line, not all three: OpenAI, Azure OpenAI, or captions off (rotate a key by rerunning the line with the new file)
./scripts/teamsync.sh enable-meetings --asr openai --openai-key-file ./secrets/openai.key
./scripts/teamsync.sh enable-meetings --asr azure --azure-endpoint https://RESOURCE.openai.azure.com --azure-deployment DEPLOYMENT --azure-key-file ./secrets/azure.key
./scripts/teamsync.sh enable-meetings --asr none
# Read-only check afterwards
./scripts/teamsync.sh doctor
```

On a layered site run the command on the data host, then `sudo ./teamsync-cluster site deploy --access-file /root/site-access.json` from the first host; on an app host it refuses. **Done when.** The command ends with `✔ The captions AI service is set` and `doctor` shows `PASS asr` with `provider openai` or `provider azure`; start a NEW meeting to see captions. **Read more.** [captions](https://teamsync-cluster-docs.pages.dev/guides/captions/), [meetings](https://teamsync-cluster-docs.pages.dev/guides/meetings/); reference [`enable-meetings`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-sh/#enable-meetings).

## AI Workspace image

**When.** An adopted site keeps its hand-built controller's workspace image, so a kit upgrade never moves it. Run on the controller host with the new kit. A kit-managed single-node site uses `workspace upgrade --candidate-kit` instead; layered sites refuse that. Every stage accepts `--dry-run`: preview each stage, ask, then rerun it without `--dry-run` (`import`, `allow`, `switch`, then `drop-old`). `WORKSPACE_CONTEXT` is the workspace cluster's context name in `/root/.kube/config`; the deploy credential file is the operator's own Google credential (never read it). `drop-old` only after the 1-hour window (the longest a workspace pod lives) with no pod left on the old image.

```bash
cd /opt/teamsync
# Read-only: old and new image, stage states and the next command
sudo ./teamsync-cluster workspace image plan
# Previews, one per stage, in this order (each real run needs the operator's yes first)
sudo ./teamsync-cluster workspace image import --deploy-credential-file /root/aiws-deploy-adc.json --dry-run
sudo ./teamsync-cluster workspace image allow --kubeconfig /root/.kube/config --context WORKSPACE_CONTEXT --dry-run
sudo ./teamsync-cluster workspace image switch --kubeconfig /root/.kube/config --context WORKSPACE_CONTEXT --dry-run
sudo ./teamsync-cluster workspace image drop-old --kubeconfig /root/.kube/config --context WORKSPACE_CONTEXT --dry-run
# Undo from any stage (preview first; add --after-complete once the transition finished)
sudo ./teamsync-cluster workspace image rollback --kubeconfig /root/.kube/config --context WORKSPACE_CONTEXT --dry-run
sudo ./teamsync-cluster workspace image status --json
```

Each stage writes `cluster/workspace-image/transition.json` and an audit log; leave them alone. **Done when.** `workspace image status` shows the transition complete, and a test room opens, attaches and stops a workspace on the new image. **Read more.** [agent-workspace](https://teamsync-cluster-docs.pages.dev/guides/agent-workspace/), [AI-WORKSPACE-AUTO.md](https://teamsync-cluster-docs.pages.dev/AI-WORKSPACE-AUTO/); reference [`workspace image plan`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#workspace-image-plan).

## Network scenarios

**When.** The question is how users, hosts or meeting media reach the site: users on other subnets or reaching it by another name or address, a reverse proxy or load balancer in front of it, an outbound company proxy with TLS inspection, a smaller MTU on a hop, a host firewall the customer owns, or meeting media that does not get through. Settle them before `config` when you can: the [network requirements](https://teamsync-cluster-docs.pages.dev/guides/network-requirements/) page is the checklist for the customer's IT. Everything is read-only until a table row's change, and each change is a product command that asks first (invariant 5) and is checked with `doctor` afterwards.

**Before.** Take the read-only picture first. The Kit column is the first kit release that has the command or finding: read the site's release from `system/BUILD_INFO.txt`, and on an older kit run the command with `--help` first; an unknown command or option is a refusal to report, never a reason to try another way. A multi-host site adds `--access-file /root/site-access.json` to every change and the admin passphrase comes from `--passphrase-file`. The site name (the one DNS name users type) is chosen in the plan before `config`; changing it later is a domain or certificate change, so ask first ([network and TLS](https://teamsync-cluster-docs.pages.dev/guides/network-tls/)).

```bash
cd /opt/teamsync
# Read-only: the ports and flows the plan needs, then the live findings (client_path_mtu, peer_path_mtu, the Egress: line, the site's addresses)
./teamsync-cluster plan
sudo ./teamsync-cluster doctor --no-diagram
sudo ./teamsync-cluster network --inspect
sudo ./teamsync-cluster entry aliases --list
sudo ./teamsync-cluster egress --show
# Single-server site with meetings (kit 5.33.166+; an older kit refuses it): meeting scaling and the meeting relay
sudo ./teamsync-cluster meeting settings --show
```

| Scenario | Finding or sign | Change (ask first) | Kit |
|---|---|---|---|
| Users on other subnets (offices, VPN, VLANs) of a `lan-only` site, also `100.64.0.0/10` | Users on that network cannot open the site; other site types refuse the list | `sudo ./teamsync-cluster network --client-networks "10.30.0.0/24,10.40.0.0/24" --passphrase-file /root/join-passphrase --yes`, then `sudo ./teamsync-cluster deploy --apply-firewall`; each network needs a route to the entry and the media hosts | kit 5.33.164+ for `100.64.0.0/10` |
| Users type another name or an address (DNS alias, IP, forwarded port) | An HTTP 421 page names the command; `doctor` warns that the certificate misses an alias | `sudo ./teamsync-cluster entry aliases --add intranet.teamsync.example.com --passphrase-file /root/join-passphrase --yes` | kit 5.33.164+, a single-server site kit 5.33.165+ |
| A reverse proxy, load balancer or WAF in front of the site | Sign-in, WebSockets or meetings fail through the proxy but work direct | No product command: the proxy passes `Host`, WebSocket upgrades, long reads and every path including `/jitsi/` and forwards the UDP media ports; follow [INSTALL.md section 3](https://teamsync-cluster-docs.pages.dev/INSTALL/#3-behind-your-own-tls-reverse-proxy--lb--自有反向代理) with the customer's IT and test through the proxy. A newer kit may add `entry` options: read `./teamsync-cluster entry --help` | any kit |
| The users' browsers go through a proxy (PAC, WPAD, Group Policy) | Sign-in or a WebSocket fails only on those PCs | No product command: IT sends the site name, its aliases and the site subnet DIRECT, or lets the proxy open CONNECT tunnels to the site ([browser proxy](https://teamsync-cluster-docs.pages.dev/guides/network-requirements/#users-browser-proxy-pac-wpad-group-policy)) | any kit |
| The site reaches the Internet only through a company proxy, with or without TLS inspection | `doctor` prints an `Egress:` FAIL that names the step (DNS, proxy unreachable, CONNECT refused, untrusted certificate) | `sudo ./teamsync-cluster egress --proxy http://proxy.example.com:8080 --extra-ca-file /root/company-root-ca.pem --passphrase-file /root/join-passphrase --yes`; the proxy must allow the licence and AI provider hosts the guide lists | kit 5.33.166+ |
| Users behind a smaller hop (IPsec, SD-WAN) reach the address but cannot sign in | `doctor` reports `client_path_mtu` and names the network | `sudo ./teamsync-cluster deploy --mtu 1400 --apply-firewall` (the size IT measured; 1500 records that the path is fine); the services on the kit's Docker network restart once | kit 5.33.165+ |
| Hosts with jumbo NICs behind a switch hop with smaller frames | `doctor` reports `peer_path_mtu` and the deploy warning `MTU mismatch a1↔b1` | None from the kit, and `--mtu` does not fix it: IT enables the frames on every switch port in between or sets the host NICs to the printed size, then the same deploy is rerun | kit 5.33.166+ |
| Users on a slow branch or VPN link (below about 1 Mbit/s) | A large `/s3/` download (recording, document, attachment) stops part-way, nginx logs `upstream prematurely closed connection`, and `docker compose exec minio printenv MINIO_IDLE_TIMEOUT` prints nothing | None to set: upgrade the kit, which recreates `minio` once with `MINIO_IDLE_TIMEOUT=10m` ([troubleshooting](https://teamsync-cluster-docs.pages.dev/guides/troubleshooting/#a-large-download-stops-before-the-end-on-a-slow-link)) | kit 5.33.166+ |
| A host firewall the customer owns (a CIS-style nftables `policy drop`) | `deploy` refuses with `firewall_foreign_drop_policy` and prints the rules for that host | IT adds the printed rules, then `sudo ./teamsync-cluster deploy --firewall-ownership customer`; the host remembers it (read-only check: `sudo ./teamsync-cluster doctor --firewall-ownership customer`) | kit 5.33.166+, an older kit takes the option on every run |
| Meeting audio and video do not get through (UDP blocked, or a proxy that carries only HTTPS) | Users join but hear nothing; `plan` lists the Meeting media UDP ports | None from the kit: IT opens those UDP ports from the users' networks to the entry or media hosts. A kit before 5.33.166, and any layered or full-HA site, has no TCP or TURN fallback | any kit |
| Users whose network blocks UDP, on a single-server site (`single`, `A+B`, `A+B+C`, `A+B+V+C`): the meeting relay (TURN on the website port) | `plan` prints `meeting_relay`; users join but hear nothing, and `jitsi-doctor.sh` on the meeting host reports `turn` and `turn-front` | Read `sudo ./teamsync-cluster meeting settings --show`, preview with `sudo ./teamsync-cluster meeting settings --set relay=on --plan`, then (ask first: the meeting host restarts its meeting services, so meetings in progress end, and the website's nginx is recreated for a few seconds) the same with `--passphrase-file /root/join-passphrase --yes`; a new site has the relay on, a site upgraded from an earlier kit has it off, and a TLS-inspecting proxy still breaks TURN over TLS | kit 5.33.166+ |
| Meeting scaling raised on an installed single-server site (`jvb_max`, `warm_spare`) | The customer firewall or NAT needs new UDP media ports | `sudo ./teamsync-cluster meeting settings --set jvb_max=3 --plan` prints the ports to open or forward and what each host does; with IT's yes and a window, the same with `--passphrase-file /root/join-passphrase --yes` (and `--access-file /root/site-access.json` on several hosts) | kit 5.33.166+ |

**Done when.** `doctor` prints `Cluster healthy` with no new `client_path_mtu`, `peer_path_mtu` or `Egress:` failure, `entry aliases --list` shows every address covered by the certificate, and a user on the affected network signs in, opens a chat and, where meetings are enabled, joins a meeting. **Read more.** [network requirements](https://teamsync-cluster-docs.pages.dev/guides/network-requirements/), [network and TLS](https://teamsync-cluster-docs.pages.dev/guides/network-tls/), [meetings](https://teamsync-cluster-docs.pages.dev/guides/meetings/), [CLUSTER.md edge cases](https://teamsync-cluster-docs.pages.dev/CLUSTER/#network-edge-cases-to-settle-before-config), [extra site addresses](https://teamsync-cluster-docs.pages.dev/CLUSTER/#extra-site-addresses-entryaliases), [company proxy](https://teamsync-cluster-docs.pages.dev/CLUSTER/#company-proxy-and-tls-inspection-networkegress_proxy-trustextra_ca_pem), [meeting relay and meeting settings](https://teamsync-cluster-docs.pages.dev/CLUSTER/#5-machine-by-machine-deployment); reference [`network`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#network), [`entry aliases`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#entry-aliases), [`egress`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#egress), [`meeting settings`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#meeting-settings), [`deploy`](https://teamsync-cluster-docs.pages.dev/reference/teamsync-cluster/#deploy).
