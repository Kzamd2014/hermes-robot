# Hermes robot: security review

Reviewed 2026-11-01. The robot has since been flashed (see "Flash result"), and
Hermes Agent and the plugin are installed (see "Install result"). Not yet
running or paired.

## Install result (2026-11-01)

- User `hermes`: no extra groups, no `sudo`, password locked, home `700`.
- Tested as that user: can't read `/home/kzamd22`, `tracker/.env` or the GitHub
  login. `chmod 750 /home/kzamd22` was needed for this; `.env` files there were
  world-readable. To undo: `chmod 755 ~`.
- `/dev/ttyACM0` is writable by all accounts while the robot is shared with
  Linux, so stop sharing it once setup is done.
- Hermes Agent v0.22.5 (`bf0203a`) in `/home/hermes/app`, from `uv.lock`. Hermes's
  review of this code is limited to the approval and tool paths below.
- Plugin v0.4.1 (`81f05a1`): passed `hermes plugins validate`, and the installed
  files match the reviewed copy.
- `/usr/local/bin/uv` was added so the `hermes` user can run `uv`.

### Robot tools locked down

Hermes defaults gave the robot 54 tools, including `terminal`, `execute_code`,
`computer_use` and `cronjob_manage`. Because the robot can't refuse a prompt,
`platform_toolsets.gadget` is now only `gadget`, `memory`, `session_search` and
`todo`. Calling disabled tools through the `tool_call` bridge was tested and
refused. Adding `web` or any other toolset widens this, so review it first.
On 2026-11-02 `search` was added after review; see "Web search (2026-11-02)".
Slash commands are limited too. `allow_admin_from` is set to a placeholder no
device matches, so the robot gets only `/new`, `/stop`, `/help` and `/whoami`.
`/yolo`, `/update`, `/restart`, `/login` and `/model` were tested and denied.
The recorded robot session was offered only `memory` and the `tool_search`,
`tool_describe` and `tool_call` bridge. The plugin's `gadget_*` tools register, but
using one on the robot has not been tested.

Paired and working 2026-11-01: voice in, Gemini reply, spoken reply. Only device
approved: `hg-36ec5ef6ebb8cb59`.

Switched to DeepSeek 2026-11-02 (`provider: deepseek`, `deepseek-v4-pro`; the
account's models are `deepseek-flash` and `deepseek-v4-pro`). Voice transcripts and
Hermes context now go to DeepSeek's servers in China; audio stays local. The key is
`DEEPSEEK_API_KEY` in `/home/hermes/.hermes/.env` and must start with `sk-`. The model
has no live data: the robot has no web tool. Lessons from the switch:

- After a 401 or 402, Hermes marks the key exhausted in `auth.json`, and a restart
  does not clear it. Run `sudo -u hermes -H /home/hermes/app/.venv/bin/hermes auth
  reset deepseek`, then restart the gateway so it reloads the status.
- DeepSeek is prepaid. An empty balance gives `402 Insufficient Balance`, and the
  robot says the request was not processed.
- `sudo systemctl restart hermes-gateway` can hang in `deactivating` for the full
  90 s stop timeout before it comes back. Wait it out.
- After a gateway restart, the robot may not reconnect by itself, so power-cycle it.
  If that fails, toggle ChromeOS port forwarding for 8765.

Speech packages must go in Hermes's managed runtime under `~/.hermes/installs/`, so
use `hermes tools post-setup faster_whisper` and `piper`. `uv sync` extras in
`/home/hermes/app` are not what the gateway loads. Test speech through
`hermes_bootstrap`, or a pass can be false.

The gateway runs as the `hermes-gateway` systemd service, installed and enabled
by the user from `hermes-gateway.service` here.
The robot needs the Chromebook's address (`192.168.1.113`), not the `100.115.x.x`
one that `hermes gadget info` prints, plus ChromeOS forwarding of port 8765.

## Flash result (2026-11-01)

- Factory backup: `backup/box128-factory.bin` (Xiaozhi 2.4.2), SHA-256
  `e7d0b479edafb789a22d46ce2c7848920bd476648db89b4afa95cceef82f98b0`. A second
  read matched, apart from Wi-Fi radio calibration data in `nvs`.
- Flashed firmware v0.4.1 at `0x0`; the write was hash-verified.
- Boot log: battery latch, display, speaker and microphone all start. Battery
  reads 4114 mV while charging.
- Touch: this is the non-touch version, so the boot warning
  `touch controller at 0x15 did not answer` is expected. Holding BOOT to talk
  does not depend on touch.
- **No CANCEL input on this unit.** BOOT is the only key, so at a prompt it can
  only answer yes (`answer_prompt(true)` in `firmware/core/src/app.cpp`). A prompt
  can be denied only from the USB console (`cancel`), or left to expire. Until
  then BOOT can't start a recording. Replies can't be cancelled from the robot
  either, and settings open only through the console. Combined with finding 1,
  don't rely on the robot for approvals: confirm before pairing that the Hermes
  setup it talks to can't reach anything worth protecting.
- Not tested yet: screen appearance, brightness, microphone, speaker, running
  on battery, power off.

## Result

No malicious code found in the plugin or the firmware patch. This is a targeted
review, not a full audit (see "What was and wasn't checked").

## Pinned versions

| Piece | Version | Where |
|---|---|---|
| Plugin | v0.4.1 (`81f05a1`) | `vendor/hermes-gadget-sdk/plugin` |
| Firmware | v0.4.1, `spotpear-box128` | `firmware/` |
| Hermes Agent | needs >= 0.21.6; latest is v0.22.5 | not installed |

Firmware SHA-256: `292307d22f5d9abd24a0316a57cccab73e9e3678629c5a06fda07504e6ddca5f`

## Findings

### 1. Approving on the robot can run commands on the computer (most important)

`plugin/adapter.py:983` (v0.4.1) passes the device's yes/no reply straight to
`resolve_gateway_approval`. The prompt appears on the robot's screen, but the
firmware decides what reply is sent. Tampered firmware could answer yes without
anyone touching the screen, and so could anyone holding the paired robot.

This corrects the earlier note, which treated approval on the robot as a safety
net and said bad firmware could not reach the computer. Treat the robot as able
to approve commands, and run Hermes where an approved command can do little harm.

### 2. Use the official firmware, not the physical-hermes build

The SDK added this board on 2026-10-18 (`8f4d295`), so the patch is no longer
needed. It applies only at its pinned commit, 472 commits behind `main`.

- `v0.4.1` official image: signature verified with `gh attestation verify`. It
  was built by GitHub Actions from the `v0.4.1` tag.
- physical-hermes image: 0.2.0, no attestation, one commit, older code.

Building from source (step 2 of the note) adds little over this, and needs a
1.5 GB toolchain.

**Caveat:** the SDK marks this board experimental: "firmware builds; not run on a
board". The two ports also disagree: the SDK drives a power latch on GPIO 3, while
the patch says the board has no latch pin. Check the "First flash" list in
`docs/hardware.md`. If it misbehaves, restore the backup. The physical-hermes
image is the fallback; the protocol version matches (1), but that pairing is
untested.

### 3. Pairing and network limits

- Anyone who can reach port 8765 can enroll and request a code, but nothing works
  until the code is approved on the host. Pending enrollments are capped.
- Default traffic is unencrypted `ws://`, readable on the same network, including
  speech and replies. Use `wss://` on networks you don't trust.
- Firmware updates are not signed: anyone who can run commands on the Hermes host
  can replace the firmware. This is documented in the SDK's `SECURITY.md`.
- Leave `GADGET_ALLOW_ALL_USERS` unset.

## Checks that came back clean

- Plugin outbound requests: only the project's GitHub releases, and only when
  running `hermes gadget update --latest`.
- No eval/exec, pickle, or obfuscated code. The one `subprocess` call runs ffmpeg
  on audio with an argument list, not a shell.
- No references to `~/.ssh`, `~/.aws`, or other locations outside Hermes' data.
- Agent tools are limited to listing devices, showing cards, and device actions.
- A device's `profile` value is checked against known profiles, so it can't be
  used for path traversal.
- Patch: board support only. No new network code, hosts, or credentials.
- Firmware has no wake word code; the mic is push-to-talk. The official source
  has a Tailscale client, off unless enabled at build time.

## What was and wasn't checked

- Read in full: `__init__`, `ota`, `releases`, `tools`, `setup`, `plugin.yaml`,
  `SECURITY.md`, and the firmware part of the patch.
- Read in part: `hub`, `adapter`, `audio`, `store`.
- Pattern scan only: the other plugin files and the firmware source.
- `camera_capture.py` was read, but is on `main` and not in v0.4.1.
- `main`-only code was read for some files; v0.4.1 got the risk scan, not a
  second full read.
- Attestation proves where the firmware was built, not that its source is safe.
- Hermes Agent itself was not reviewed. Not tested on hardware.

## Re-check and hardening (2026-11-02)

Read-only security and health re-checks, plus an upstream release check.
Everything was working: robot connected, no DeepSeek 401/402 since the 17:12
restart, and the robot toolsets still exactly `gadget`, `memory`,
`session_search`, `todo`, with no device as admin.

Changes made:

- **Service hardened.** `hermes-gateway.service` adds `ProtectHome=read-only`,
  `UMask=0077`, syscall and address-family filters, and namespace, clock,
  hostname, kernel-log and `/proc` protections. `/home/hermes/app` is now
  read-only inside the service, so the agent can't rewrite its own code.
  `systemd-analyze security` exposure went from 4.9 to 1.6. The old unit is
  at `/etc/systemd/system/hermes-gateway.service.bak-20261102`. A restart takes
  about 90 seconds to stop, which is normal.
- **No login shell for `hermes`.** It is now `/usr/sbin/nologin`. Use
  `sudo -u hermes -H <command>` or `sudo -u hermes -s /bin/bash`; `sudo -iu hermes`
  no longer works.
- **Factory backup** is now mode 400.

Still open:

- **Port 8765 is open to the LAN.** The gateway listens on `0.0.0.0:8765` and
  ChromeOS forwarding exposes it to the network over plain `ws://`. Turn the
  forward on only while using the robot.
- **SQLite 3.50.4 WAL-reset warning.** Harmless: Hermes falls back to
  `journal_mode=DELETE`. Fixing it needs a newer `uv` (installed 0.11.8) for a
  Python with SQLite 3.51.3+, then a venv rebuild. Left until the next Hermes
  upgrade.
- **Upstream (checked 2026-11-02).** Hermes Agent v0.22.6 is out but is an
  uncurated, unsigned roll-up with no security advisory; wait for v0.23.0.
  Plugin and firmware are still v0.4.1. BOOT still only answers yes, so
  finding 1 stands. After any Hermes update, re-check the robot toolsets, that
  `/yolo` and admin commands stay denied, and that the new webapp is off.

## Web search (2026-11-02)

Added at the user's request so the robot can answer questions about current
events.

- **Toolset:** `search` added to `platform_toolsets.gadget`, giving `web_search`
  only. The wider `web` toolset was not added, so the robot cannot fetch
  arbitrary pages with `web_extract`.
- **Provider:** Brave Search (`web.search_backend: brave-free`, bundled
  `web-brave-free` plugin, free tier of 2,000 queries a month). It needs no new
  packages. The key is `BRAVE_SEARCH_API_KEY` in `/home/hermes/.hermes/.env`.
  The old `GOOGLE_API_KEY` was removed from that file.
- **Risk:** search snippets are untrusted web text that reaches the model, so a
  page could try prompt injection. With the robot's tools, the worst case is a
  bad memory or todo entry, or private details leaking into a search query sent
  to Brave. Search queries also go to Brave. Clear suspicious memories if
  replies start acting oddly.
- **Key handling:** the first Brave key was exposed during setup and was
  replaced. Inspect `.env` by variable name and value length only; never
  `source` it or print it.
- **Undo:** remove `search` and the `web:` block from `config.yaml` (backup at
  `config.yaml.bak-20261102-search`), then restart the gateway.

## This machine

- Looks like ChromeOS Linux (Crostini). The robot can't reach the container
  directly: its address is internal, so 8765 needs ChromeOS port forwarding.
- No Docker or Podman, and no `iptables`, `nft`, or `ufw`, so the note's steps 4
  and 6 can't be done as written. A separate Linux user is the simple option for
  step 4. Router or ChromeOS forwarding has to cover step 6.
- This account has `sudo` and a logged-in GitHub CLI, so Hermes should not run as
  this user.
- No robot visible over USB. ChromeOS must share it with Linux first.
- Ollama is installed with no models. Hermes still needs a model and speech setup.

## Backup command

The SDK's form, which sets the 16 MB size explicitly:

```bash
esptool.py --chip esp32s3 read_flash 0 0x1000000 box128-factory.bin
```
