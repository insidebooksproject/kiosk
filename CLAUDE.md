# ibp-kiosk

One Debian 13 image for every IBP volunteer machine. It boots into a
full-screen launcher with one tile per task (TDCJ Book Portal, IBP Requests,
IBP Packages, Web Browser, Ship Individual, Ship Bulk, Ship Manual) and
nothing else.
Every machine is the same: all the tiles and both kinds of label printer,
so any machine can be used for any task (there are no per-machine profiles
since 2026-11-26). The repo is `insidebooksproject/kiosk` (public); the
product, and everything it installs, is named `ibp-kiosk`. Build, install and run it: `README.md`. The
apps, printers and status checks: `docs/apps.md`. Why it is built this way,
and the rollout: `docs/design.md`. The launcher: `launcher/README.md`. This
file: the layout, the contracts between the parts, releasing, and the
machines.

It replaces `jonkensta/ibp-book-portal-kiosk` (the Chromebook's Firefox
kiosk; archived 2026-11-25, not moved to the organisation), whose installer
this one grew from.

## Layout and ownership

| Path | What |
|---|---|
| `build.sh` | Builds `build/ibp-kiosk-<hostname>.iso`: the current Debian netinst ISO plus an unattended install entry and `/kiosk/payload.cpio.gz` (preseed, this repo, secrets) |
| `installer/` | Preseed, USB boot menu, `early.sh` (picks the disk), `late.sh` (runs `setup.sh` in the new system) |
| `setup.sh` | Turns a minimal Debian 13 into a station: installs `packages/*.txt`, copies `rootfs/` and the launcher, creates the `kiosk` user, then sources `setup.d/*.sh` in order. Rerunnable |
| `packages/*.txt` | Debian packages, one per line, `#` comments. `setup.sh` installs the union |
| `setup.d/NN-name.sh` | Steps `setup.sh` runs in order after copying `rootfs/` (POSIX sh, sourced with the variables below) |
| `rootfs/` | Files copied to `/`, laid out by absolute path; the launcher's config is `rootfs/etc/ibp-kiosk/station.toml` |
| `launcher/` | The launcher, a Python package `ibp_kiosk` (PySide6) with tests |
| `test-vm.sh` | Installs and boots the image in QEMU |

## Contracts

### Names and paths on the installed system

- Config directory `/etc/ibp-kiosk/`: `log-upload.conf` (root 0600),
  `tailscale-authkey` (root 0600, deleted after use), `update.conf`
  (optional, 0644: `UPDATE_BRANCH`, `UPDATE_URL`), `apps.conf` (optional,
  never installed: start-page and server URLs, `docs/apps.md`), and from
  `rootfs/` `station.toml`, `foot.ini`, `labwc/` and `waybar/`.
- The shipping apps' one config (since 2026-11-28):
  `/home/kiosk/.config/shippy/config.ini` (kiosk:kiosk 0600, directory
  0700). shippy gets it with `--config`; shippy-gui reads and writes
  `config.ini` in its working directory, which is that directory. Stations
  set up before then still have the unread old `/etc/ibp-kiosk/shippy.ini`
  and `/home/kiosk/.config/shippy-gui/` (`docs/apps.md`).
- Launcher code: `launcher/ibp_kiosk/` is copied to
  `/usr/local/lib/ibp-kiosk/ibp_kiosk/` and run with the system `python3` and
  Debian's PySide6 packages (no venv, no network needed to start it).
- `/var/lib/ibp-kiosk-log-upload/` (root 0700, the upload's
  `StateDirectory=`): the journal export's `cursor` and `journal/`, the
  files waiting to be copied (kept 30 days); its temporary files
  (`journal.tmp`, `cursor.new`, `failed-units.tmp`) sit beside them, never
  in `journal/`, and every run first removes any a killed run left.
- The journal export's files on the share (the digest on ibp-server reads
  them, `docs/apps.md`, "Journal export"): `<hostname>/journal/` holds
  `journal-<date>.jsonl` (entries appended, whole lines only, a rare
  duplicate after a crash, same `__CURSOR`) and
  `failed-units-<date>.jsonl` (rewritten at every run with the units failed
  now; empty when none is), one of each per UTC day.
- Log priorities: a line the launcher, `ibp-kiosk-app` or
  `ibp-kiosk-update` logs as a warning or error goes to the journal at that
  priority (a `<N>` prefix, or `logger -p`; the launcher sends each record,
  traceback included, as one entry through journald's socket with
  identifier `ibp-kiosk`), since the log upload exports only warning and
  above. Output at info (what the tiles print) stays on
  the station.
- Users: `ibp` (admin, sudo, SSH keys only, created by the installer) and
  `kiosk` (no password, autologin on tty1, runs the session).
- Everything this project installs is named `ibp-kiosk-*`, except
  `/usr/sbin/policy-rc.d`, whose name Debian fixes.

### Commands (all in `/usr/local/bin`)

| Command | Does |
|---|---|
| `ibp-kiosk-session` | Started from the `kiosk` login on tty1; runs labwc, which starts the launcher |
| `ibp-kiosk-launcher` | Runs the launcher (`python3 -m ibp_kiosk`) |
| `ibp-kiosk-launcher home` | Tells the running launcher to close the current app and show the tiles. labwc binds Super to it, and the bar's Home button runs it |
| `ibp-kiosk-bar` | Started by labwc's autostart: runs the bar across the top of the screen (waybar, `/etc/ibp-kiosk/waybar/`) with a Home button, the hostname, the battery and the clock, and starts it again if it stops |
| `ibp-kiosk-bar battery` | The bar's battery text as waybar JSON: `ibp-kiosk-status battery`, with class `low` when that check fails |
| `ibp-kiosk-app portal` | Firefox on the TDCJ Book Portal, own profile: an ordinary window with tabs (not kiosk mode) whose close button returns to the tiles |
| `ibp-kiosk-app requests` | The same on the IBP frontend, own profile |
| `ibp-kiosk-app packages` | The same on the IBP frontend's packages page (`/packages`), in the `requests` profile |
| `ibp-kiosk-app web` | The same on a blank tab, own profile (any other site) |
| `ibp-kiosk-app ship-individual` / `ship-bulk` | shippy in a maximized terminal whose title bar names the mode and has a close button |
| `ibp-kiosk-app ship-manual` | shippy-gui, with the same title bar ("Ship Manual") |
| `ibp-kiosk-app wifi` | `nmtui` in the same kind of terminal (admin screen) |
| `ibp-kiosk-app print-diag` | `ibp-print-diag` in the same kind of terminal, open until a key is pressed (admin screen) |
| `ibp-kiosk-tool TOOL COMMAND` | Installs or upgrades shippy, shippy-gui or ibp-printing from its `deploy` branch as a uv tool, then runs COMMAND (`docs/apps.md`) |
| `ibp-kiosk-log-upload` | Copies the label-printer logs (and the print server's, to `<hostname>/print-server/`) to the station's Samba share, and first exports the journal's IBP entries at warning and above and the failed units to `<share>/<hostname>/journal/` (`docs/apps.md`, "Journal export"); run by `ibp-kiosk-log-upload.timer` |
| `ibp-kiosk-update` | Run as root by `ibp-kiosk-update.service` at boot: when the `deploy` branch of this repo has moved, clones it and runs its `setup.sh`; state in `/var/lib/ibp-kiosk/update` (`commit`, `src`, `status`) |
| `ibp-kiosk-update stop` | The unit's `ExecStop=`: ends a run that is still checking; at a shutdown during `setup.sh`, shows "Finishing an update" on tty8 while the shutdown waits (up to 2 minutes) |
| `ibp-kiosk-status network\|server\|printer-shipping\|printer-package\|printers\|update\|battery` | One status check (`printers` is both printer checks as one, the one the strip shows): exit 0 = fine, non-zero = problem; first line of stdout is a short text for the volunteer (`battery` prints nothing on a machine with no battery) |

`ibp-kiosk-app` runs in the foreground and exits when the app closes; its
exit status and its stderr/stdout are what the launcher shows on a failure.
Once their app has run, the terminal tiles exit 0 whatever it did: an error
stays on the terminal's screen until a key is pressed, so the launcher's
failure screen would add nothing.

### `/etc/ibp-kiosk/station.toml`

```toml
[station]                    # optional
autostart = "ship-individual"  # optional tile id: started at boot; when
                             # it exits the launcher shows as usual

[[tile]]
id = "ship-individual"
label = "Ship Individual"
description = "Mail a package to one inmate"   # optional, small text
command = ["ibp-kiosk-app", "ship-individual"]

[[status]]                   # status strip, left to right
label = "Printer"
command = ["ibp-kiosk-status", "printers"]
interval = 15                # seconds between checks (default 15)

[[admin]]                    # admin screen entries, same keys as [[tile]]
id = "wifi"
label = "Wi-Fi"
command = ["ibp-kiosk-app", "wifi"]
```

The launcher is generic: it knows nothing about Firefox, shippy or printers.
It only runs these commands. Unknown keys are errors, and an `autostart` that
names no tile is an error (the launcher shows a config-error screen).

### Launcher behaviour the other parts rely on

- **Home.** The launcher holds a lock on
  `$XDG_RUNTIME_DIR/ibp-kiosk/launcher.pid`; `ibp-kiosk-launcher home` sends
  that pid SIGUSR1 and exits 0 if there is no launcher. labwc binds Super
  (either side, pressed alone) to it.
- **Admin screen:** Ctrl+Alt+A, only when no app is running. labwc must not
  bind it.
- **Failure screen:** shown when an app exits non-zero or within 3 seconds,
  unless the launcher stopped it (Home key), with its last 15 lines of
  output. `ibp-kiosk-app` must print a reason and exit non-zero when it
  can't start something.
- **Power commands** can be replaced with `IBP_KIOSK_POWEROFF` and
  `IBP_KIOSK_REBOOT` (for tests and the VM).
- **Maximized, not full screen**, like every app: a full-screen window
  would cover the bar. The bar takes 40 pixels at the top of the screen.
- Wayland app_id `ibp-kiosk-launcher`. labwc's config is in
  `/etc/ibp-kiosk/labwc/`; the launcher is labwc's session client (`-S`), so
  the session ends, and getty restarts it, if the launcher exits.

### Variables `setup.sh` gives `setup.d/*.sh`

`KIOSK_SRC` (this repo's files on the target), `KIOSK_SECRETS` (secrets
directory, may be empty), `KIOSK_LIVE` (1 on a running system, empty in
the installer's chroot: only restart services when it is set), and the
functions `shutting_down` (true once a shutdown or restart has begun) and
`live_systemctl ARGS...`. Steps must be safe to rerun and must not call
`exit`. On a live system a step starts, stops, restarts and reloads units
only through `live_systemctl`, which never waits for the job and does
nothing during a shutdown: a shutdown waits for `setup.sh`, so a
`systemctl` that waits on a job then never returns (it hung `ibp-bilbo`
for 10 minutes on 2026-11-26). `rootfs/usr/sbin/policy-rc.d` does the same
for package scripts that apt runs. `setup.sh [SECRETS_DIR]`; a rerun
deletes the `/etc/ibp-kiosk/profile.conf` that stations installed before
2026-11-26 have.

### Secrets directory (written by `build.sh`, every file optional)

`authorized_keys`, `wifi/*.nmconnection` (`ibp-wifi`, `ibp-site-wifi`),
`tailscale-authkey`, `update.conf` (`UPDATE_BRANCH=`; not a secret, it rides
along), `shippy.ini` (the shipping apps' config; an old secrets
directory's `shippy-gui.ini` is used only when there is no `shippy.ini`,
with a warning), `log-upload.conf`
(`SHARE=//host/share`, the host by its tailnet name, `USERNAME=`,
`PASSWORD=`), `force-broadcom-sta`
(empty; test builds only). A rerun without a secrets directory leaves the
installed ones alone. `build.sh`'s settings are in `README.md`, step 1.

## Releasing

The repo is public (since 2026-11-25) so stations can fetch it without a
credential: nothing secret goes in it, in any commit. Every station that
follows `deploy` (the default) runs that branch's `setup.sh` as root at its
next boot, so a broken `deploy` breaks every station. Release like the apps:
merge into `main`, try it in the VM (`UPDATE_URL` in the VM's
`/etc/ibp-kiosk/update.conf` can point at a local clone), then fast-forward
`deploy` to `main` (`git push origin main:deploy`). `setup.sh` and every
`setup.d` step must stay safe to rerun on a live station with no secrets
directory, and must not restart the session. A failed run keeps the old
commit recorded and is retried at the next boot, and so does one a
shutdown cuts off (a shutdown waits 2 minutes for `setup.sh`). Test a
change to `setup.sh` or a `setup.d` step with a reboot during a real
`setup.sh` run, not a stand-in that only sleeps.

## Rules

- Never commit secrets or anything under `build/`. The ISO holds the Wi-Fi
  password, API keys and the admin password hash.
- The installer erases a disk. `early.sh` installs only when exactly one
  internal (non-USB) disk is present, and the boot menu never starts on its
  own.
- Commits: one line, `tag: summary` (`feat`, `bugfix`, `docs`, `test`,
  `chore`, `refactor`), no attribution lines. Work on a feature branch in a
  worktree under `.claude/worktrees/`.
- Shell is POSIX `sh` on the target (`setup.sh`, `setup.d`, `rootfs` scripts)
  and passes `shellcheck`. `build.sh` and `test-vm.sh` may use bash.
- Test a station in the QEMU VM (`test-vm.sh`: headless, VNC and SSH on
  localhost only), never in a privileged container running systemd as
  init: on 2026-12-29 one took over the workstation's display and console
  and forced a restart.

## State

Built 2026-11-24. The only install on real hardware, on the MacBook
`ibp-bilbo`, is not trustworthy (see Machines).

Tested in the QEMU VM (`KIOSK_TEST=1 ./build.sh`, `./test-vm.sh install`,
then `shipping` profile, dummy credentials, 4 GB): the unattended install
onto an NVMe disk; boot into the launcher; the Book Portal tile (reaches
the ID.me sign-in); Ship Individual and Ship Bulk (shippy in foot, reports no printer);
Ship Manual (shippy-gui maximized, its Settings dialog as a dialog); the Home
key (Super); the admin screen and `nmtui`; the label watcher service; the
power button; a reboot; and the installer's refusal with two internal
disks (`./test-vm.sh install --two-disks`: it waits at partitioning and both
disks stay empty). That run predates the 2026-11-25 changes (Firefox as an
ordinary window, the title bars, the IBP Packages tile, the status chips,
the boot updater); this file records no test of them.

The bar (2026-11-26) was tested in the VM with a fake battery
(`IBP_KIOSK_SYS`): it shows above the launcher, Firefox and shippy; each
battery text; the Home button closes the app; and it comes back when
killed. The battery check also ran on `ibp-bilbo` on mains power ("Plugged
in (86%)"). The bar itself, and the estimate on battery, have not been seen
on real hardware.

Tested in the VM 2026-11-26 (Firefox ESR 153.7): Firefox forgets a
volunteer's cookies, site storage and history after a clean close, after
SIGTERM (what the Home key sends) and after SIGKILL, and the next start's
first request carries no old cookie; the extension's storage is unchanged;
the Book Portal tile still reaches the ID.me sign-in.

The boot updater's shutdown wait and status texts were tested in the VM
2026-11-26 (then `portal` profile, 2 GB, a local `deploy` branch whose
`setup.sh` only sleeps): the Updates chip goes "Checking…", "Updating…",
"Updated (restart to finish)", or "Checking…" then "Could not check (no
internet?)" with the source unreachable. A reboot during `setup.sh` showed
"Finishing an update, please wait. Don't turn the computer off." on tty8
within 4 seconds and until the reboot; it waited until `setup.sh` ended
(40 s), or 2 min 1 s before killing one that ran on, and the next boot
redid that update. A reboot while checking took under a second, and
neither a plain reboot nor an update ending while the system runs shows
anything. Not seen on real hardware (the switch to tty8 on Intel graphics).

That test missed a deadlock, which hung `ibp-bilbo` for 10 minutes on
2026-11-26: a reboot during `40-apply.sh` left its `systemctl reload ssh`
waiting on the shutdown, which waited on it. Tested in the VM the same day
(then `portal` profile, 2 GB, a real `setup.sh` from a local branch with a
25-second sleep before `40-apply.sh`'s live changes, reboot during the
sleep): without `live_systemctl` the shutdown hung until the 2-minute kill
and the update wasn't recorded; with it, every live change printed
"shutting down; skipped", `setup.sh` finished and was recorded, and the
reboot went on at once. A normal rerun still restarts the services.
`policy-rc.d` is installed 0755 and allows actions outside a shutdown; its
refusal during a shutdown, with apt upgrading a package, is untested.

Not tested: any real hardware (PM-2411-BT and DYMO printers, Wi-Fi, the Acer
laptops, the Chromebook's 2 GB); the IBP Requests page itself (the server
isn't reachable from the VM); the print server with a real DYMO; log
upload to the real share; Tailscale join. `docs/apps.md` has the apps' own
"Not verified" list and `docs/design.md` the rollout.

The removal of profiles (`201d796`) was tested in the VM 2026-11-26 at
2 GB: a fresh install shows all six tiles and five status chips (then one
per printer; one "Printer" chip since), with the print server, CUPS and the
label watcher running and the low-memory prefs installed; with the Book Portal open, 1.1 GB used and 870 MB available. An
old `portal` install (`e62aa7d`) updated by its boot updater from a local
`main` in 32 s, removed `profile.conf`, and came back with every tile. A
reboot at the end of a rerun shut down in 2 s; a reboot during the first,
longer run (apt and the app installs) was not caught.

Tested in the VM 2026-11-28 before `deploy` moved from `1fafee0` to
`fbc9b9b` (4 GB, `KIOSK_TEST=1`): a station in the old layout (separate
`shippy` and `shippy-gui` uv tools, two configs) updated itself from a local
`main` in 6 s, replaced the two tools with one `shippy[gui]`, and copied the
GUI config to `/home/kiosk/.config/shippy/config.ini` (kiosk 0600, old files
kept); Ship Individual, Ship Bulk and Ship Manual started on it; Ship
Manual's Settings, Save rewrote it and Ship Individual still read it; a
fresh install from `main`; a rerun with an old stick's two secrets kept the
migrated file; a reboot during the real `shippy[gui]` install showed
"Finishing an update" on tty8 and recorded the update, and a power cut
there redid it at the next boot; the extension came from the GitHub Pages
URL at 0.7.1 (a profile already on 0.7.1 from the old URL keeps it; later
versions arrive through its `update_url`). Since shippy's merge (2026-11-28)
a fresh install from `1fafee0` couldn't install the separate shippy-gui
tool ("Executables already exist"); `fbc9b9b` fixes that.

The journal export in `ibp-kiosk-log-upload` (2026-11-28, the error
reporting in the IBP workspace's `docs/error-reporting.md`) was tested in
the VM 2026-11-28 at `dad3c28` (4 GB, `KIOSK_TEST=1`, Debian 13.8, systemd
257, dummy credentials; `deploy` not yet moved, still `b0aa5eb`): a fresh
install booted into the launcher with all six tiles. Run as root under
its unit (from the timer, then `systemctl start`), the export wrote the
`ibp-kiosk-app` and `ibp-kiosk` entries at warning and above, and systemd's
"Failed with result" for a failing system unit and a failing `kiosk` user
unit, but not an info entry or one from another identifier; the
failed-units file held both units (`UNIT`, and `USER_UNIT` through
`setpriv`). With the test ISO's unresolvable share, and again with the
VM's own Samba stopped, the unit failed after the mount error and the
files waited in the spool; with the share back they were copied
byte-identical to `<share>/test-station/journal/`, beside the label
watcher's and the print server's logs. A second run with nothing new left
the day file and the cursor unchanged (`-n` with `--cursor-file` works on
257). Units reset: the failed-units file was emptied, on the share too. An
export made to fail (a directory where `journal.tmp` goes) logged "journal
export failed; going on with the upload" at warning and the label-printer
logs were still copied; the next run exported the waiting entry once. The
launcher's failure screen (Ship Manual killed) and `ibp-kiosk-app`'s
"shippy stopped with exit status 137" reached the journal at priority 3
and the share. After all the runs and reboots the day file had 19 entries
and no repeated `__CURSOR`. The journal is persistent: journald.conf
leaves `Storage=` at its default (`auto`), and Debian creates
`/var/log/journal/<machine-id>/`, so earlier boots stay readable
(`journalctl --list-boots`). The boot updater then followed a root-owned
bare repo in the VM (`UPDATE_URL=/srv/kiosk-test.git`; a repo owned by
`ibp` fails git's ownership check under the unit, though not under
`sudo`) with a local branch whose `40-apply.sh` sleeps 45 s before its
live changes. A reboot during that sleep in a real `setup.sh` run showed
"Finishing an update" on tty8, waited out the sleep (47 s from the
reboot to the journal stopping), skipped every live change ("shutting
down; skipped"), recorded the update and went on; no hang. The next
update (to `dad3c28`) completed in 6 s with the live changes applied and
the launcher left running (same pid). After a reboot: the launcher with
every tile, the system `running` with no failed units, the print server,
CUPS, the label watcher and the log-upload timer active, and the timer's
run 2 minutes after boot exported a new entry and a new failed unit. A
reboot while the updater was still checking took 2 s.

Seen in that run: while `setup.sh` copies `rootfs/` (before its `chmod`
loop), `/usr/local/bin` scripts are briefly not executable, so a status
check that runs then fails with "Permission denied" (once per chip, in one
of two updates). That had always been so; since the journal export the
launcher logs it at priority 3, so the digest would see these errors at an
update. Fixed 2026-12-07 (branch `bugfix/rootfs-atomic-install`): each file
is installed under a temporary name with its final mode and renamed over
its target.

The review fixes (the day budget counted in whole entries, the cursor
moved only past entries written, each copy tried on its own; the launcher
writing each record to journald's socket as one entry) were tested in the
VM 2026-11-28 at `53466b5` (4 GB, `KIOSK_TEST=1`, Debian 13.8, systemd
257, dummy credentials, the share a Samba share in the VM itself): a fresh
install booted into the launcher with all six tiles. A status check
whose command holds a NUL byte (Popen's `ValueError`, logged with
`log.exception`) gave one `journalctl -t ibp-kiosk` entry at priority 3
whose `MESSAGE` held the whole 31-line traceback, with `CODE_FILE`,
`CODE_LINE` and `CODE_FUNC`, and the export wrote it as one JSONL line.
Under its unit (from the timer, then `systemctl start`), a second run left
the day file and the cursor unchanged. With
`IBP_KIOSK_JOURNAL_MAX_DAY_BYTES` set in a drop-in to the day file's size
plus two of five new entries and 100 bytes, the run wrote those two
(3565 of 3665 bytes) and saved the second one's cursor, and the other
three stayed after it in the journal; a run with 100 bytes of room, and
one with none ("over ... bytes today"), changed neither file; with the
drop-in removed the next run wrote the three and the runs' warnings once,
no repeated `__CURSOR`. With the share's `print-server` folder read-only,
the label-printer logs (one deleted on the share) and a new journal entry
were still copied and the unit failed (exit 1). With the VM's Samba
stopped the unit failed at the mount and the new entry waited in the
spool; with it back, both files were copied byte-identical. After a
reboot: the launcher with every tile, the system `running` with no failed
units, the print server, the label watcher and the log-upload timer
active, and the timer's run copied all three. `setup.sh` and `setup.d`
didn't change, so no reboot during a `setup.sh` run was tried.

The Web Browser tile and the centred last row (2026-12-07, branch
`feat/web-tile`) were tested in the VM at `26595aa` (4 GB, `KIOSK_TEST=1`,
the 2026-11-28 test install updated by running the branch's `setup.sh`,
then the launcher's `ui.py` copied in for the layout fixes): seven tiles,
all the same width, Web Browser alone and centred under IBP Requests, its
description on one line; arrow keys reach it from the row above and go
back up to IBP Requests; it opens Firefox's `web` profile on an empty tab
with the address bar focused, and Home closes it.

The rootfs install by rename (2026-12-07, branch
`bugfix/rootfs-atomic-install`) was tested in the VM (4 GB, `KIOSK_TEST=1`,
the web-tile test install, the boot updater following a root-owned bare
repo in the VM). With a loop running `ibp-kiosk-status update` through
`subprocess` as fast as it could during a live `setup.sh` run (no secrets
directory), the old `setup.sh` failed it with "Permission denied" 133
times in 9609 runs and 144 in 6815; the new one never did, in three runs
of 6706 to 8621. Boot updates to the branch logged no launcher warning or
error. A reboot 20 s into the copy of a real `setup.sh`, from a test
commit that sleeps 1 s after each file: the updater logged that it was
waiting for the update ("Finishing an update" was on tty8 in the same test
of the branch's first version), the shutdown waited 24 s while the copy
and the steps finished (live changes "shutting down; skipped"), recorded
the update and went on; the status loop ran 40250 times during that copy
with no failure. A reboot requested in the middle of an unmodified run's
copy (by a test unit that watched for it) reached the updater 1.6 s later,
in `50-apps.sh`; it waited, recorded the update and went on. After each:
no leftover temporary file, every script 0755, the system `running` with
no failed units.

The journal export's cause lines (`bugfix/journal-export-cause`: every
failing step of the journal and failed-units exports warns with what
failed, before the generic "journal export failed" line) were tested in
the VM 2026-12-29 at `cc88a84` (4 GB, the 2026-11-26 test install through
a qcow2 overlay, Debian 13.8, dash 0.5.12-12, dummy credentials, no log
share, so every run ended at the mount). The VM updated itself from
`201d796` through `ibp-kiosk-update` and rebooted into the session with
no failed units. Under the unit: a normal run exported a test warning; a
`journalctl -F` made to exit 3 logged `journal export: journalctl -F
SYSLOG_IDENTIFIER failed (exit status 3): ...` at priority 4 before the
generic line; one made to hang logged `... timed out (30 s)` after 30 s;
and the next run exported both cause lines and both generic lines.

Known rough edges:
- A bad or missing Google Maps key makes shippy-gui exit with a Python
  traceback, which the launcher's failure screen shows as is.
- shippy's "no printer" text names the Windows folder `Downloads\to-print`.
- With QEMU's `virtio-vga`, terminal windows show stale frames; `test-vm.sh`
  uses a plain framebuffer. Not seen as a problem outside the VM, but check
  the terminal tiles first on real hardware.

## Machines

Host names are `ibp-<name>`, where the name is a Tolkien character (decided
2026-11-25): short, easy to spell aloud, no villains (`ibp-frodo`,
`ibp-pippin`, `ibp-merry`, `ibp-gimli`). The name belongs to the hardware and
stays when the machine moves to another task.

Every kiosk machine joins the **IBP tailnet** (GitHub organisation
`insidebooksproject`, set up 2026-11-25), never jstarr's personal one. Build
with `KIOSK_TAILSCALE_AUTHKEY` set to the hidden field `auth-key-station` of
Bitwarden `tailscale insidebooksproject`: it tags the machine
`tag:ibp-station`, which may reach the server on tcp 80 and 445 only. Don't
sign a station in interactively: an untagged machine belongs to the person
and gets admin access. The existing hosts moved to it on 2026-11-26
(`ops/tailnet-move.md` in the IBP workspace, the `meta` repo): ibp-server is
`ibp-server` (`100.92.207.121`) there, and the Windows shipping laptops took
the names `ibp-pippin` and `ibp-merry`. Stations reach the server by its
tailnet name, `ibp-server.tail9e3f62.ts.net`, never its LAN address, so
they work on any network: the shipping config since 2026-12-03, the IBP
Requests and IBP Packages tiles, the IBP server chip and the log share's
example since 2026-12-07 (`docs/apps.md`). That needs Tailscale up and its DNS (MagicDNS), which
`tailscale up` accepts by default.

### Chromebook `ibp-frodo`

The 2 GB Chromebook that ran the old Book Portal kiosk: 14 GB eMMC
(`/dev/mmcblk0`), 1.9 GB of RAM. Installed 2026-11-26 from the USB stick
(profile `portal`, written from `main` at `5b46eb4`); on the LAN as
`ibp-frodo.local` (`192.168.1.41`); SSH `ibp`, host key under the alias
`ibp-frodo` (`-o HostKeyAlias=ibp-frodo`: an older `known_hosts` entry for
that address belongs to another machine). On the IBP tailnet as
`ibp-frodo` (`100.86.84.5`, `tag:ibp-station`), not shared to jstarr's
personal tailnet.

After `deploy` moved to `201d796` the same day, two restarts gave it every
tile: the first ran the update (2 minutes, including shippy-gui), the
second started the launcher with the new tiles. The print server, CUPS and
the label watcher run; 435 MB used at the tiles. Updated again to `1fafee0`
(one "Printer" status chip) the same day. Its stick still holds the Wi-Fi
passwords, admin password hash and tailnet station key.

It has the real shipping config since 2026-12-03 (at `a9298c2`): a shipping
laptop's `config.ini`, with `url` set to the server's tailnet name
(`http://ibp-server.tail9e3f62.ts.net/api`, which it reaches), staged as
`~/secrets/shippy.ini` and installed by `sudo sh
/var/lib/ibp-kiosk/update/src/setup.sh ~/secrets` (exit 0; the staged copy
deleted after). The shipping tiles haven't been tried on it yet. Its log
share (`log-upload.conf`, `ibp-logs-frodo`) was installed the same way on
2026-12-10, and the first upload reached `ibp-server`.

### MacBook `ibp-bilbo` (model A1278)

Reinstalled from the stick 2026-11-25 and checked over SSH
(`ibp@ibp-bilbo.local`): `product_name` is `MacBookPro9,2`, Ethernet and
Wi-Fi are both up, it joined the IBP tailnet as `ibp-bilbo`, and the boot
updater brought it to the current `deploy`. It is at IBP, with `ibp-frodo`
(as of 2026-11-28); its IBP server chip has not been checked there.

It has the real shipping config since 2026-12-03 (at `a9298c2`), installed
the same way as `ibp-frodo`'s, from the same file; it reaches the server by
its tailnet name. Ship Manual bought postage and printed the label on it
that day, end to end: the first shipment from a station, and the first
check of the PM-2411-BT on this machine. Ship Individual hasn't been tried.
Its log share (`log-upload.conf`, `ibp-logs-bilbo`) was installed on
2026-12-10, and the first upload reached `ibp-server`. The config it had
before (placeholders apart from
the Google Maps key, copied from shippy-gui's by the first update with the
shared config) is next to the new one as `config.ini.bak-20261203-114533`.
SSH as `ibp` at `100.85.103.58` takes jstarr's pop-os key (from the build)
and jstarr-laptop's (appended to `authorized_keys` by hand, 2026-12-03).

Closing the lid shuts it down (checked 2026-11-26). Not yet checked on it:
the Broadcom driver step's log. The stick still holds
the Wi-Fi passwords, the Tailscale key and the admin password hash.

Its install stick (the 14.6 GB USB flash drive as written 2026-11-25 from
`main` at `685e362`; since rewritten for `ibp-frodo`, below): profile
`shipping`, hostname `ibp-bilbo` (the first stick, and
the 2026-11-24 install, called the machine `ibp-april`); Wi-Fi profiles
`ibp-wifi` (home 2.4 GHz, Bitwarden `Home WIFI 2.4G`) and `ibp-site-wifi`
(Bitwarden `IBP WIFI`); the `ibp` admin password is Bitwarden `ibp-kiosk`;
the IBP tailnet's station key, so it joins as `ibp-bilbo` on first boot. It
updates itself from `deploy` at boot. shippy and shippy-gui have
**placeholder** configs (no real API keys): the shipping tiles open but
can't look up requests or buy postage. No log share.

The disk: the internal SSD (Patriot P210 128GB) was not usable: link CRC
errors at 6 Gbps and no IDENTIFY at lower speeds, coming and going with
reseating the flex cable and with the bottom cover on or off.
`libata.force=` options (`nologdir`, `1.5Gbps`, `noncq`) did not get around
it. After a reseat one install went through (2026-11-24) and boots into the
launcher, so the installer, boot, Intel graphics and labwc work on it. That
install is not trustworthy: the Network check says "could not run", sshd
resets every connection before its banner, and Ctrl+Option+(fn)+F2 did not
reach a console (it does in the VM). Files damaged by the bad link is the
likely cause, never confirmed (no shell access). Don't debug it; reinstall
after the cable.

The model: the serial's model code (DTY3) reads as the 13-inch Mid 2012
MacBook Pro (MacBookPro9,2: Intel HD 4000 graphics, Intel SATA and xHCI,
matching the installer's logs); confirm with
`cat /sys/class/dmi/id/product_name` (confirmed 2026-11-25). RAM and Wi-Fi
chip are still unknown.
The Broadcom `wl` driver step (`setup.d/30-broadcom.sh`) built in the VM
with `KIOSK_TEST_BROADCOM_STA=1` but has not run on the hardware.
