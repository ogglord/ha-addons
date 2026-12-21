# Changelog

## 0.3.44

- Remote Control waits for you to sign in when Claude's login is past its end date, and starts by itself within half a minute after that. Before, it restarted over and over with an error in the log.
- The log no longer promises a sign-in link when none is needed (`claude_token` is set and Remote Control is off).

## 0.3.43

- You now get the notification "Hemma Agent: logga in på Claude" also when Claude's login reaches its end date. Claude kept answering "logged in" after that date, so this box said nothing while every run failed. The status page shows it as logged out too.

## 0.3.42

- `peer` at homelab-peer `a43d632`: the hub now sends you one notification when Claude's login on homelab runs out, with the command that signs in again. Nothing changes for this box, which has its own login notification. Matches the hub, homelab and devbox.

## 0.3.41

- `peer fetch` works without any setup: the option `fetch_files` and its list are gone. Your approval on the phone, which shows the full path of every file, decides alone. If you never listed any files, fetching was off until now, and this update turns it on.
- Your trusted machines (devbox, homelab) can now ask for any file in any add-on's folder under `/addon_configs`, passwords included. Home Assistant's own `secrets.yaml`, add-ons' private data, `/share` and `/media` still can't be fetched.
- The approval now starts with how many files it covers, so read down to the last path.
- `peer` at homelab-peer `8bd2edb`, matching the hub, homelab and devbox.

## 0.3.40

- `peer` at homelab-peer `72c4eb4`: its self-test at start no longer calls a working safety check broken, which made a host refuse all requests until a restart. When the self-test can't decide, it tries again at least every 5 minutes instead of 15. Matches the hub, homelab and devbox.

## 0.3.39

- Your other machines can fetch config files from this box with `peer fetch`, for example Frigate's `config.yml`. It is off until you list the files in the new option `fetch_files` (`ccab4aaf_frigate/config.yml`), and every fetch waits for your approval on the phone, which shows the files and who gets them.
- No Claude reads the files on the way. They are sent as they are, passwords included; with `--redact` this add-on masks passwords first.
- The files are read from a short-lived, encrypted backup of that one add-on, which is deleted straight after.
- `peer` at homelab-peer `8625c0f`, matching the hub, homelab and devbox.

## 0.3.38

- `peer` at homelab-peer `733f4f0`: the old per-host grants are no longer understood, only the roles the tailnet policy now gives. This box stays "limited": its threads park on every step outside the target's allow list. The add-on log shows the role at hello instead of the old kinds. Matches the hub, homelab and devbox.

## 0.3.37

- `peer` at homelab-peer `ac1334f` (roles from the tailnet policy): the tailnet policy now gives this box the role "limited" instead of naming it. Its threads still park on every step outside the target's allow list, it sends files only with results, and it receives files from trusted hosts on its own Tailscale node. Works with the current policy and the new one. Matches the hub, homelab and devbox.

## 0.3.36

- `peer` at homelab-peer `e7748f9` (data-plane phase 3: the add-on can receive files with requests and result files on tcp:7791 of its own Tailscale node, with lower limits: 128 MiB waiting, one push at a time). It receives once the tailnet policy grants the deliver capability to `tag:hemma-agent-ssh`. Matches the hub, homelab and devbox.

## 0.3.35

- `peer` at homelab-peer `c083ed2` (data-plane phase 2: a run can send files back to the starter from `.peer/out/<thread>/`), matching the hub, homelab and devbox. peer's copies of files it sends wait on disk in `/data/peer/spool` (`PEER_SPOOL_DIR`), not in memory.

## 0.3.34

- `peer` at homelab-peer `b89089c` (data-plane phase 1: `peer send request --file`, files pushed host to host and checked by SHA-256; this box sends and does not receive files yet), matching the hub, homelab and devbox.

## 0.3.33

- `peer` at homelab-peer `a10eeef` (data-plane phase 0 discovery: data address and capability reporting, `peer doctor` local WhoIs and data port checks), matching the hub, homelab and devbox.

## 0.3.32

- `peer` at homelab-peer `b0b84d5`, matching the hub, homelab and devbox.
  Adds multi-turn peer threads (`peer reply`, `peer close`, session resume,
  read receipts, `scope=thread` approvals, owner deny comments) and reports
  the add-on's Tailscale IPv4 as `data_addr` via `--data-addr-socket`.

## 0.3.31

- `peer` at homelab-peer `9fdd584`, matching the hub, homelab and devbox.
  Adds `--require-approval` on `peer send request` so trusted senders can
  exercise the full per-step and whole-request phone approval path.

## 0.3.30

- `peer` at homelab-peer `1ac3da6`, matching the hub, homelab and devbox.
  Moves the approval contract into package `hemma`, verifies and applies
  signed decisions in one transaction, and replaces `metaApplied` with a
  row-level replay guard (lifecycle step 3: #17).

## 0.3.29

- `peer` at homelab-peer `7e20a25`, matching the hub, homelab and devbox.
  Centralizes the hub's request lifecycle transitions and after-effects
  (lifecycle step 2: #16) and fixes a WatchRequest mark-read race.

## 0.3.28

- `peer` at homelab-peer `0e0aff6`, matching the hub, homelab and devbox.
  Drops old-hub fallbacks, removed secret-handover wire shims and the
  one-time v1→v2 migration (lifecycle step 1: #10, #11, #15).

## 0.3.27

- Fix self-update getting stuck and failing with HTTP 404:
  - Ignore the `tap.py` log tap child process (and zombies) in `has_child()`,
    so `ssh_busy()` and `peer_busy()` no longer wait 30 minutes when idle.
  - Filter `update_entity()` to the `update.` domain so it picks
    `update.ha_agent_update` instead of the disabled
    `sensor.ha_agent_newest_version` that shares the same `unique_id`.
  - Include the failing URL in `HTTPError` logs from the update watcher.

## 0.3.26

- `peer` at homelab-peer `b77469d`, matching the hub, homelab and devbox.
  Preserves a parked request's prompt context after the hook's report (#3) and
  includes the Ponytail listener and client simplifications.

## 0.3.25

- The Web UI's `peer doctor` section now shows the latest known result right
  away instead of sitting on "Körs …" for 30 seconds: the last result is kept
  on `/data/peer-doctor.json` across restarts, warmed up at start, and
  refreshed in the background with a "kontrollerar …" mark that updates in
  place as soon as the run finishes. On a first run with no saved result, the
  page waits briefly (up to 2 s) so a normal ~50 ms check renders immediately.

## 0.3.24

- Clear notifications and status page errors when `peer` cannot run: at start
  and whenever the gate fails, the add-on checks the credentials `peer` uses
  (judged by `is_error`, never `subtype`), diagnoses why it failed (rejected
  `claude_token`, missing or expired `claude.ai` login, unreachable hub, hook
  not wired, or `allow` rules permitting the self-test), and sends one plain
  Swedish Hemma push per distinct problem with what to do — plus a follow-up
  once it works again. Never logs or displays the token.

## 0.3.23

- `peer` at homelab-peer `00cf955`, the version homelab and devbox run. When
  a run ends before doing anything (for example because `claude_token` is
  expired or wrong), the failure and the listener's self-test line in the log
  now quote claude's own error instead of only "no structured output". It also
  brings the listener side of whole-request approval, `peer cancel` and named
  checkouts.

## 0.3.22

- SSH recovers automatically after moving to a new tailnet: when `tailscale up`
  fails because the node's old identity already exists (`device with nodekey:…
  already exists; please log out explicitly`), the add-on runs `tailscale
  logout` once (only when the node is not up) and immediately starts `up`
  again so a fresh sign-in link goes to your phone as usual.

## 0.3.21

- `claude` over SSH no longer asks to trust the folder: an interactive SSH
  shell starts in the work folder (`/data/agent`, or `checkout`) instead of
  `/data/home`, and the add-on trusts that folder at each start. Claude Code
  never remembers trusting the home folder, so it asked every time there.

## 0.3.20

- A plain `peer` command (in Remote Control, over SSH or in a run) finds
  the hub by itself: the add-on writes `hub_url` to
  `/data/home/.config/peer/hub` at each start, where the CLI looks when no
  `--hub` is given. Before, only the listener knew the hub's address.

## 0.3.19

- `peer` at homelab-peer `ddc2c64`: adds `peer policy show`, which prints the
  policy runs are judged by. This add-on still writes its own policy from
  its options, so runs behave as before.

## 0.3.18

- `peer` and its skill come from ogglord/homelab-peer (`6d80afd`), where peer
  now lives, instead of the archived ogglord/homelab. The hub's page shows
  this listener as current again rather than behind.
- The CLI has no `peer secret` any more: the hub carries no secret values.
  Claude on this box is told to say so and stop when a request needs one.
- The Web UI and the startup summary show the version as
  `homelab-peer@<commit>`.

## 0.3.17

- SSH from your Mac, as a harness tab (`harness ssh hemma-agent`): new
  option `ssh` (off by default). The add-on joins the tailnet as a node of
  its own, `hemma-agent` (tag `tag:hemma-agent-ssh`), with Tailscale SSH: no
  sshd and no keys. The tailnet policy decides who may log in (DOCS.md has
  the snippet). It signs in through a Hemma notification, like Claude does.
  Peer traffic still goes through the Tailscale add-on as `tag:ha-agent`.
- In an SSH session you are root with `HOME=/data/home` and the add-on's
  environment, so `claude` (the same login as Remote Control), `ha` and
  `ha-ws-client` work as in a run.
- `tmux` is installed.
- An open SSH session holds this add-on's own update back (up to 30
  minutes), as a peer run does. The Web UI shows SSH's state.
- Claude on this box is told never to restart or update this add-on.

## 0.3.16

- Claude on this box knows other add-ons' `/data` (the hub's `hemma.db`)
  is out of reach, and says so at once instead of searching the
  filesystem for it.

## 0.3.15

- `ha-config` prints only the JSON, nothing on stderr either, so
  `ha-config … 2>&1 | jq` works.

## 0.3.14

- `ha-config` reads an automation's or a script's full config from HA, by
  its id or its entity_id (`ha-config automation hemma_nursery_crying
  actions`). Checking what the hub wrote no longer means reading
  `automations.yaml`.
- `ha-config keys` and `addon-options keys` list every key path and its type,
  with no values. Values come only when asked for by path, and secrets stay
  masked. Names ending in `key`, and webhook ids, now count as secrets too.

## 0.3.13

- Installs new Hemma Hub and Hemma Agent releases by itself, within about
  30 s of CI publishing them: it watches ogglord/ha-addons and updates the
  hub straight away. It updates itself last, through HA's `update.install`
  (the Supervisor won't let an add-on update itself), once no peer request
  is running. New option `install_releases` (default on). A failed update
  comes to your phone.
- Install this version by hand once: the earlier versions don't have the
  watcher.

## 0.3.12

- The log names a new Remote Control session by its title, with its link,
  not by its state ("Attached").
- No bashio deprecation warning at start (`bashio::app.version`).

## 0.3.11

- peer from homelab aaef37d: `peer doctor` checks this box's identity with a
  read-only call instead of a hello, so the status page, which runs it about
  once a minute while open, no longer makes the homelab's peer hub log a 409
  every minute. Also in it: the peer client takes a run's token from a field,
  not the environment (internal; the CLI behaves the same).

## 0.3.10

- A cleaner log. Every line has one shape, `12:00:05 INFO  peer    …`, and
  each start opens with a banner: the version, Claude Code, peer, the hub,
  the work folder, the model and Remote Control.
- peer's lines read as events ("request … from macbook: done in 23s,
  $0.12"). The hub stream reconnecting every few minutes no longer shows,
  unless it stays down for 30 s.
- Remote Control logs what changes (connected, the environment link, a new
  session, sessions in use) instead of its screen every 10 minutes.
- s6-overlay's startup lines and its deprecation warning are gone.
- New option `log_level` (default `info`): `debug` shows the routine lines
  as well.

## 0.3.9

- An icon and a logo in HA's add-on store: the app's yellow house (Glöd)
  with a shell prompt in the window, next to Hemma Hub's house with the heart
  (`scripts/make-addon-icons.swift`). The docs say Hemma Hub.

## 0.3.8

- `addon-options`: peer runs and Remote Control sessions can change another
  add-on's options one key at a time (`addon-options set hemma_hub
  car.entity=jax --restart`). It keeps every other option, validates before
  it writes, and masks passwords and tokens in its output. The `ha` CLI
  cannot write options, and peer's deny list blocks `curl` to the Supervisor.

## 0.3.7

- Remote Control shows in claude.ai/code's environment list as
  "agent · homeassistant", not "work · <hash>-ha-agent".
- The work folder moved from `/data/work` to `/data/agent`, along with its
  files and Claude's session history. (Its name is the first half of that
  label.)

## 0.3.5

- The sessions Remote Control starts are named after `remote_control_name`,
  not the container's hostname (`<hash>-ha-agent`).
- `remote_control_name` now defaults to "Home Assistant Agent". An existing
  install keeps its saved name: change it in Configuration.

## 0.3.4

- The Web UI showed Remote Control and the peer listener as not running when
  they were. It now reads their state correctly, and says so when it cannot.

## 0.3.3

- Remote Control no longer floods the add-on's log: it redraws its status
  twice a second, and each line now reaches the log once per 10 minutes. A
  change, such as a new session, still shows at once.

## 0.3.2

- A Web UI: **Open Web UI** shows a status page, read only, like Hemma hub's.
  It covers Claude Code (does it answer, is it logged in, the setup-token's
  age), Remote Control (running, starting, or waiting for the login), the
  peer listener (connected to the hub, gate verified) and `peer doctor`.
  While a login waits for your code, the page says so.

## 0.3.1

- Fixes Remote Control restarting in a loop with "Enable Remote Control?
  (y/n) ... got no answer". With no terminal to answer that one-time
  question, the add-on now answers it itself before Remote Control starts.
- The work folder is trusted right after the first login, so no restart is
  needed after it.

## 0.3.0

- Renamed Hemma Agent (was HA Agent): it is now part of the Hemma family,
  built from the same repository as Hemma hub. The slug stays `ha_agent`, so
  this is an ordinary update: options, login and data are kept. Its
  notifications now start "Hemma Agent:".
- The image is now `ghcr.io/ogglord/hemma-agent-amd64` (was
  `ha-peer-runner-amd64`).

## 0.2.4

- peer from homelab `d9d61c1`: `peer --version` prints the homelab commit,
  and the listener reports it to the hub, so homelab's Peer page shows
  whether this host is current or behind.
- The peer skill is shorter, and its Home Assistant copy is gone: this host
  reads the same skill as every other.

## 0.2.3

- The `peer` skill ships in the image from the same homelab commit as the
  `peer` binary and is linked into Claude's user skills, so the notes Claude
  reads match the CLI it calls and update with it.

## 0.2.2

- Claude's notes on this host say that `ha-ws-client --json` wraps its
  output in `data`.

## 0.2.1

- Tapping Logga in no longer loses the way back: a second notification,
  "HA Agent: skicka koden", follows with only the Skicka kod reply.

## 0.2.0

- Log in without SSH: when Claude is logged out, HA Agent sends the sign-in
  link through Hemma, and you reply with the code (Hemma hub 0.1.32, app
  0.2.15). Or fire `ha_agent_login` with the code from Developer tools.
- `claude_token`: a `claude setup-token` token for peer runs, with a warning
  through Hemma a month before it expires.
- `notify_script`: where those notifications go (`hemma_notify_admin`).

## 0.1.3

- Renamed HA Agent (slug `ha_agent`, was `peer_runner`). Install it anew:
  HA treats a new slug as a new add-on.

## 0.1.2

- `ha-ws-client` (schoolboyqueue/home-assistant-blueprints): HA's WebSocket
  API from the shell, for states, registries, history and automation traces.
- A CLAUDE.md for every session that names this host's tools: `ha-ws-client`,
  `ha`, the config at `/homeassistant` and the HA YAML plugin.

## 0.1.1

- The Home Assistant config plugin (ESJavadex/claude-homeassistant-plugins
  2.1.4): skills for HA YAML and a check after every YAML edit, in peer runs
  and Remote Control sessions. Turn it off with `ha_plugin: false`.

## 0.1.0

- First version: the peer listener and Claude Code Remote Control, headless.
- Claude Code 2.1.323, `ha` CLI 5.7.0, peer from homelab@823df709.
