# jewmox-install.py
xmas but you're still not using jewmox??
  
Proxmox VE subscription unlocker, free repo configurator, JewMOX UI rebrand, and built-in AI support chat inside the Proxmox Support tab.

Run as root on a Proxmox VE host (PVE 6/7/8/9, amd64 or arm64).

## What it unlocks

| Item | Effect |
| --- | --- |
| Subscription API | Reports `active`, level `p` (Premium), 8-socket key (`pve8p-deadbeef42` on amd64, `pve8p-arm-deadbeef42` on arm64). Covers single and dual-socket hosts. |
| `/etc/subscription` | Writes a checksum-valid active license file. Unlocks `pvestatd`, cluster resource level, `pvesubscription`, `pveceph` subscription gate, and package-update notifications. |
| Subscription endpoints | Patches `read_etc_subscription`, `write_etc_subscription`, `update`, `set`, and `delete` so Check, Upload, and Remove do not break the unlock. |
| Web UI nag | `proxmoxlib.js` and `proxmoxlib.min.js` no longer show the "No valid subscription" warning. |
| PVE repository | Disables `pve-enterprise`, enables official free `pve-no-subscription` for the detected Debian codename. |
| Ceph repository | Disables `ceph-<release>` enterprise repo, enables official free `ceph-<release>` `no-subscription` repo. |
| Ceph defaults | Patches `pveceph` CLI and web install wizard so new Ceph installs default to the free `no-subscription` repo instead of the enterprise repo. |
| JewMOX branding | Replaces Proxmox logos, favicon, PWA/mobile icons, login title, and workspace title with JewMOX branding. |
| Upgrade persistence | Installs itself to `/usr/local/sbin/jewmox-install.py` and adds `/etc/apt/apt.conf.d/99jewmox-install` so patches are re-applied after package upgrades. |
| Support UI | Adds a JewMOX AI Support chat to Datacenter -> Support: streaming replies, markdown rendering, ticket history, right-click ticket delete, auto-refresh, and a Settings dialog for the NVIDIA API key. |

Paid `enterprise.proxmox.com` still requires a real vendor key. The script disables it and uses the official free no-subscription repos, which carry the same Proxmox and Ceph packages.

## One-line install

```bash
curl -fsSL https://raw.githubusercontent.com/teampcp/JewMox/main/jewmox-install.py -o /tmp/jewmox-install.py && sudo python3 /tmp/jewmox-install.py
```

If the file is already on the machine:

```bash
sudo python3 jewmox-install.py
```

## Support tickets (JewMOX AI)

Built into the same `jewmox-install.py` script and into the Proxmox UI under Datacenter -> Support.
Open Datacenter -> Support, click Settings, paste an NVIDIA API key, and save. No restart needed.
Requires Proxmox permission `Sys.Audit` for reading and `Sys.Modify` for saving config/tickets on `/` (root@pam has both).

```bash
sudo python3 jewmox-install.py support config --set-key   # interactive, hidden input
sudo python3 jewmox-install.py support config --show
sudo python3 jewmox-install.py support new "Subject" "Description"
sudo python3 jewmox-install.py support list
sudo python3 jewmox-install.py support show 1
sudo python3 jewmox-install.py support reply 1 "Message"
sudo python3 jewmox-install.py support close 1
sudo python3 jewmox-install.py support reopen 1
sudo python3 jewmox-install.py support delete 1 --yes
sudo python3 jewmox-install.py support chat "Quick question"
sudo python3 jewmox-install.py support status
sudo python3 jewmox-install.py support portal --host 127.0.0.1 --port 8765
```

- Default model: `nvidia/nemotron-3-ultra-550b-a55b` (configurable with `support config --model` or `/etc/jewmox/support.json`)
- API key sources: `config --key`, `NVIDIA_API_KEY` or `JEWMOX_NVIDIA_API_KEY` env vars
- UI: `https://<host>:8006` -> Datacenter -> Support -> JewMOX AI Support panel (streaming AI replies, markdown rendering, ticket history, settings)
- Right-click a ticket in Tickets list to open or delete it
- Support panel is responsive and composer stays at the bottom; tickets and open chat auto-refresh every 10 seconds
- Config file: `/etc/jewmox/support.json` (mode 0640, `root:www-data` or `www-data:www-data`)
- Ticket database: `/var/lib/jewmox-support/tickets.db` (mode 0660, group `www-data`)
- Portal: optional local web ticket UI at `http://127.0.0.1:8765`
- Streaming: AI replies stream into the chat via background job polling; no blocking loading popup.
- No API key is embedded in the script.
- AI access is read-only: it sees a small host context summary and can only suggest commands; it cannot execute commands or change the server.
- PVE API permissions: `Sys.Audit` on `/` to read support config/tickets; `Sys.Modify` on `/` to save settings, create/reply/close/delete tickets, and use AI chat.
- Support files are group-readable/writable only by `root` and `www-data`; never world readable.

## Commands

| Command | What it does |
| --- | --- |
| `sudo python3 jewmox-install.py` | Apply everything: patch subscription API, write `/etc/subscription`, patch UI nag, configure free PVE/Ceph repos, apply JewMOX branding, install upgrade hook, run `apt-get update`, restart services, verify, print summary. |
| `sudo python3 jewmox-install.py --dry-run` | Show planned changes without modifying files, running apt update, or restarting services. |
| `sudo python3 jewmox-install.py --check` | Read-only verification of the current unlock state. Alias: `--verify-only`. Exit 0 if all checks pass. |
| `sudo python3 jewmox-install.py --restore` | Restore original files from backups. Keeps state and backups so you can re-apply. |
| `sudo python3 jewmox-install.py --uninstall` | Restore original files, remove APT hook, installed copy, state directory, and backups. |
| `sudo python3 jewmox-install.py --version` | Print script version. |
| `sudo python3 jewmox-install.py --help` | Show CLI help. |

## Apply options

| Option | What it does |
| --- | --- |
| `--no-rebrand` | Skip JewMOX logo, favicon, PWA icon, and title patches. |
| `--no-subscription-patch` | Skip patching `/usr/share/perl5/PVE/API2/Subscription.pm`. |
| `--no-license-file` | Skip writing `/etc/subscription`. |
| `--no-ui-nag` | Skip patching `proxmoxlib.js` / `proxmoxlib.min.js`. |
| `--no-support-ui` | Skip installing the JewMOX Support UI and API endpoints. |
| `--no-repos` | Skip all repository configuration. |
| `--no-pve-repo` | Skip PVE repo changes (enterprise disable, no-subscription enable). |
| `--no-ceph-repos` | Skip Ceph repo changes. |
| `--no-apt-update` | Skip `apt-get update` validation. |
| `--no-install-hook` | Do not copy script to `/usr/local/sbin` or install APT hook. |
| `--no-restart` | Do not restart `pvedaemon`, `pveproxy`, `pvestatd`. |
| `--no-verify` | Skip post-apply verification checks. |
| `--force` | Keep changes if verification or apt update fails. |
| `--codename CODENAME` | Override detected Debian codename (for example `trixie`, `bookworm`, `bullseye`). |
| `--state-dir PATH` | Use a custom state/backup directory instead of `/var/lib/jewmox-install`. |

## Output options

| Option | What it does |
| --- | --- |
| `--quiet` | Suppress normal output. Errors and warnings still print. |
| `--verbose` | Print detailed actions and extra diagnostics. |
| `--color MODE` | Set color mode: `auto`, `always`, or `never`. |
| `--no-color` | Same as `--color never`. |
| `--hook` | Internal APT hook mode: quiet, no apt update, no self-install, no verification. |
| `--no-elevate` | Internal flag to prevent sudo re-exec loop. |

## Examples

```bash
# normal install
sudo python3 jewmox-install.py

# plan only
sudo python3 jewmox-install.py --dry-run

# verify current state
sudo python3 jewmox-install.py --check

# crack only, no branding, no apt update
sudo python3 jewmox-install.py --no-rebrand --no-apt-update

# apply, keep changes even if verification fails
sudo python3 jewmox-install.py --force

# restore originals, keep backups
sudo python3 jewmox-install.py --restore

# full removal
sudo python3 jewmox-install.py --uninstall
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success or no failures. |
| `1` | Usage, root, or host precondition error. |
| `2` | Apply or verification failed; rollback succeeded or changes were reverted. |
| `3` | Apply or verification failed and rollback failed. |
| `4` | `--restore` or `--uninstall` failed. |
| `130` | Interrupted (Ctrl-C). |

## Files touched

| Path | Purpose |
| --- | --- |
| `/usr/share/perl5/PVE/API2/Subscription.pm` | Subscription API patches. |
| `/usr/share/perl5/PVE/API2/JewMOX.pm` | Support API endpoints under `/api2/json/jewmox/...`. |
| `/usr/share/perl5/PVE/API2.pm` | Registers the JewMOX API route. |
| `/usr/share/perl5/PVE/CLI/pveceph.pm` | Ceph install defaults to free `no-subscription` repo. |
| `/usr/share/pve-manager/js/pvemanagerlib.js` | Support chat UI, Ceph wizard default, title rebrand. |
| `/etc/subscription` | Fake active license file (mode 0600). |
| `/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.js` | UI nag bypass. |
| `/usr/share/javascript/proxmox-widget-toolkit/proxmoxlib.min.js` | UI nag bypass (minified). |
| `/etc/apt/sources.list.d/*` | PVE and Ceph repo changes. |
| `/usr/share/pve-manager/images/*` | Desktop logos, favicon. |
| `/usr/share/javascript/proxmox-widget-toolkit/images/*` | PVE 9 header logo and symbol. |
| `/usr/share/pve-yew-mobile-gui/*` | PVE 9 mobile PWA icons, title, manifest. |
| `/usr/local/sbin/jewmox-install.py` | Installed copy. |
| `/etc/apt/apt.conf.d/99jewmox-install` | APT post-invoke hook. |
| `/var/lib/jewmox-install/` | Manifest, backups, lock file (mode 0700). |
| `/etc/jewmox/support.json` | NVIDIA API key and support config (mode 0640, no world access). |
| `/var/lib/jewmox-support/tickets.db` | Support tickets and AI jobs database (mode 0660). |
