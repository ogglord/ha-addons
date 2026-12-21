# Hemma Agent

Runs the homelab `peer` listener and Claude Code on this box, with no
terminal. Its Web UI is a status page. Peer requests sent to host `homeassistant` run as
headless `claude -p` in auto mode. Claude Code Remote Control (on by default)
lets you start a session here from claude.ai/code or the Claude app. SSH
(off by default) lets you open a terminal here from your Mac or devbox over
Tailscale SSH.

## Before you start

- The Tailscale add-on must run in TUN mode (`userspace_networking: false`)
  and advertise `tag:ha-agent`. This add-on reaches the hub through the host's
  tailnet route; the hub knows the box by Tailscale WhoIs.
- Stop the old Claude Terminal add-on (claude-code-ha) first. Two listeners
  would both claim requests for `homeassistant`.
- Set `hub_url` in Configuration (the hub's tailnet address, port 7790).

## Logging in

Remote Control needs the claude.ai login (your Max subscription); a
`setup-token` is not enough for it. The add-on logs in by itself, with no SSH:

1. When Claude is logged out, or its login has reached its end date, this
   add-on sends a Hemma notification, "Hemma Agent: logga in på Claude"
   (Hemma Hub 0.1.32 and app 0.2.15 or later). The same link is in this add-on's log.
2. Tap **Logga in** and sign in on claude.ai. The page shows a code.
3. A second notification, "Hemma Agent: skicka koden", arrives. Long-press it
   (or pull the banner down), tap **Skicka kod**, paste the code and send.
   Without Hemma: Developer tools › Events, event type `ha_agent_login`,
   event data `code: <the code>`, Fire event.
4. "Claude är inloggat" follows, and Remote Control and the peer listener
   start.

A link waits two hours; after that a fresh one comes. The login lives in
`/data/home` and Claude refreshes it there, so it survives restarts, updates
and backups. It has an end date, some weeks after you logged in; the
notification comes again then.

### Runs on a setup-token (optional)

Run `claude setup-token` on your Mac and paste the token into `claude_token`.
Peer runs then use it instead of the claude.ai login, so they keep working
whatever happens to it. It lasts a year; the add-on warns you through Hemma a
month before.

## The Web UI

**Open Web UI** (or the sidebar, if you turn that on) shows, read only, and
reloads every 30 seconds:

- **Claude Code:** that it answers, the claude.ai login (and, when logged
  out, whether a login waits for your code), the setup-token's age, and
  Remote Control: running, starting, or waiting for the login, with a link
  to it in claude.ai/code when it prints one.
- **Peer:** whether the listener is connected to the hub, and its gate
  (requests run only once the canary has verified it).
- **peer doctor:** the path to the hub, this box's identity and its peer
  capability, run at most once a minute.

## Options

| Option | What it does |
|---|---|
| `hub_url` | The peer hub, `http://<tailnet IP>:7790`. |
| `allow`, `deny` | Tool rules in Claude Code's permission syntax. Empty uses peer's built-in lists. The built-in deny list has `curl` and `wget`, so add your own lists if runs need them. |
| `policy_environment`, `policy_allow`, `policy_hard_deny` | Auto mode's prose rules for peer runs and Remote Control sessions. `$defaults` keeps Claude Code's built-ins. |
| `model` | The model for runs and sessions. Empty uses Claude's default. |
| `checkout` | A git checkout to work in, such as `/homeassistant` if HA's config is a repo. Each peer request gets its own worktree; Remote Control sessions start in the checkout. Empty uses `/data/agent`. |
| `remote_control` | Starts Remote Control. |
| `remote_control_name` | The name of Remote Control and of the sessions it starts, in claude.ai/code and the Claude app. |
| `claude_token` | A `claude setup-token` token for peer runs (see above). |
| `notify_script` | The HA script that reaches your phone: `hemma_notify_admin`. Empty: the log only. |
| `install_releases` | Installs a new Hemma Hub or Hemma Agent within 30 s of its release being published (see below). `false`: you update them in HA. |
| `ssh` | SSH from your Mac over Tailscale SSH (see below). Off by default. |
| `ssh_hostname` | This add-on's name on the tailnet: `ssh root@<name>`. Default `hemma-agent`. |
| `log_level` | How much this add-on's log says: `info` (the default) logs requests, logins, sessions and anything wrong; `debug` adds the routine lines, such as the hub stream reconnecting and each run starting. |
| `ha_plugin` | The `homeassistant-config` plugin (ESJavadex/claude-homeassistant-plugins): skills for writing and checking HA YAML, and a hook that checks a YAML file after Claude edits it. The pinned copy ships with the add-on. |

## SSH from your Mac or devbox

With `ssh` on, this add-on joins your tailnet as a node of its own,
`hemma-agent`, and runs Tailscale SSH: no sshd and no keys, and the tailnet
policy decides who may log in. `ssh hemma-agent` then opens a terminal here
over Tailscale SSH. Claude Code works interactively in it and links can be
opened or copied locally.

The node runs Tailscale in userspace mode, beside the Tailscale add-on. Peer
traffic keeps going through the Tailscale add-on, so the hub still sees this
box as `tag:ha-agent`. The SSH node never carries that tag.

### Setting it up

1. In the tailnet policy (Tailscale's admin console), let yourself hand out
   the tag, let only your Mac reach port 22, and let your user log in as root:

   ```jsonc
   "tagOwners": { "tag:hemma-agent-ssh": ["<you>"] },
   "grants": [
     // Only the Mac, and only SSH. Nothing goes from the tag anywhere.
     { "src": ["<your Mac's 100.x address>"], "dst": ["tag:hemma-agent-ssh"], "ip": ["tcp:22"] }
   ],
   "ssh": [
     { "action": "accept", "src": ["<you>"], "dst": ["tag:hemma-agent-ssh"], "users": ["root"] }
   ]
   ```

   An SSH rule can't name a device, so the grant is what keeps it to the
   Mac. Both have to allow a login.
2. Turn on `ssh` and restart the add-on.
3. A Hemma notification, "Hemma Agent: logga in på Tailscale", brings the
   sign-in link (it is in this log too). Sign in as the tag's owner. A second
   notification says when it is up.
4. On your client machine, add the host to `~/.ssh/config`:

   ```
   Host hemma-agent
     User root
   ```

The node's key is kept in `/data/tailscale`, so restarts and updates keep it
signed in. It is left out of backups: after a restore it asks for a sign-in
again. Remove the old `hemma-agent` machine in the admin console then.

### In the session

- You are root, `HOME` is `/data/home`, and the add-on's environment
  (`SUPERVISOR_TOKEN` and the rest) is set, so `claude`, `ha`, `ha-ws-client`
  and the other tools work as they do in a run. `claude` uses the same
  claude.ai login as Remote Control. It asks before it uses a tool, as
  Claude does at a terminal.
- **tmux** is installed. It keeps a session through a dropped connection,
  but not through an add-on restart or update.
- An open SSH session holds this add-on's own update back, as a peer run
  does (up to 30 minutes). A detached tmux session doesn't.
- Never restart, stop or update this add-on from the session: that ends it.

## Fetching files with peer

A trusted machine on the peer hub (devbox, homelab) can fetch files from
other add-ons' config folders, such as Frigate's `config.yml`:

```sh
peer fetch --target homeassistant --out ~/frigate ccab4aaf_frigate/config.yml
```

- **Your approval on the phone is the gate.** Every fetch waits for it, and
  nothing is read before it. The app shows every file's full path, whether
  passwords are included, and which machine gets the files. There is nothing
  to set up here, so read the paths before you approve.
- **What can be fetched:** any plain file in any installed add-on's folder
  under `/addon_configs`, named exactly as `<add-on slug>/<path>`. At most 16
  files at a time, 32 MiB each and 64 MiB in all.
- **What can't:** Home Assistant's own config (`secrets.yaml`), add-ons'
  private `/data`, `/share`, `/media`, links, and folders as a whole. Limited
  machines and running requests can't fetch at all.
- No Claude reads the files. They go from this add-on to the machine that
  asked over the tailnet, and the command there prints only names, sizes and
  hashes.
- **The files are sent as they are, passwords included.** With `--redact` this
  add-on masks them first, in YAML and JSON files: values under names such as
  `password` or `token`, logins and keys in URLs and commands, and anything
  long that looks like a key. It also drops comments. It goes by how things
  look, so it can still miss a password in free text.
- This add-on can't see other add-ons' folders. So each fetch makes a
  Supervisor backup of just that add-on, encrypted with a one-time password,
  takes the files out of it and deletes it. If a fetch is cut off, you may see
  a backup called `hemma-agent-fetch-…` in Home Assistant for up to 20
  minutes after this add-on is back; it is encrypted and nobody has its
  password. An add-on that stops for its backups (`backup: cold`)
  stops for a moment; Frigate doesn't.
- A database (`frigate.db`) is copied while it is in use, so the copy can lack
  the last writes. A file over 32 MiB is not sent.

## Installing releases

With `install_releases` on (the default), this add-on watches the add-on
repository it came from. When a release is published, it updates Hemma Hub
straight away, then itself. A running peer request finishes first (up to 30
minutes). A Remote Control session in use is cut off: start it again once the
add-on is back, which takes about a minute. A failed update is in this log
and comes to your phone through `notify_script`.

The Supervisor doesn't let an add-on update itself, so this add-on asks Home
Assistant to (`update.install` on its update entity). HA may take up to five
minutes to see the new version, so the agent's own update can lag the hub's.

## What runs can reach

`ha-ws-client` (HA's WebSocket API: states, registries, history, automation traces), `ha` (the Supervisor CLI), `ha-config` (an automation's or a script's config as HA loaded it, by its id or entity_id), `addon-options` (another add-on's options, one key at a time, the rest kept; `keys` lists them with no values), `curl`, `jq`, `yq`, `git`, `ssh`,
`mosquitto_pub`/`mosquitto_sub`, `tmux`, HA's config at `/homeassistant`, and
`/share`. The add-on has the Supervisor's `manager` role, so it can change
other add-ons' options (a Mosquitto login, for example).

Every session reads `/etc/claude-code/CLAUDE.md` from the image, which tells
Claude about these tools. Your own notes can go in `/data/home/.claude/CLAUDE.md`.

Remote Control runs in auto mode as root on this box. Anyone signed in to
your claude.ai account can start a session here. Turn it off with
`remote_control: false` if that's more than you want.

## Troubleshooting

- **Claude hangs or crashes on every call:** the CPU lacks AVX. On a
  Proxmox or QEMU VM, set the CPU type to `host`.
- **"gate verified" never appears:** Claude isn't logged in, or this Claude
  build fails peer's gate. Status and secrets still flow; requests wait.
- **No notification:** check `notify_script`, and that the Hemma Hub is
  0.1.32 or later. The link is in this log either way.
- **Remote Control asks "Enable Remote Control? (y/n)" or says the folder is
  untrusted:** the add-on answers both itself before Remote Control starts
  (0.3.1 and later). On an older version, update.
