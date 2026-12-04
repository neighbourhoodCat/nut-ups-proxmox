# NUT + APC UPS on Proxmox: Graceful Shutdown on Power Loss

A from-scratch guide to getting a USB-connected APC UPS to shut your Proxmox host down safely when the power goes out — and to switch the UPS off afterward so everything comes back clean. Written against a real setup (APC Back-UPS BX950MI on a Proxmox host), tested against an actual outage.

This is the standalone case: the UPS plugs into the same machine that monitors it and shuts itself down. Sharing the UPS with *other* machines on the network is covered as an optional add-on in section 14, and the Proxmox-specific parts (guest shutdown time, BIOS power-on, notifications) in section 15.

## Tested on

- **Proxmox VE:** 9.2.4, re-checked on 9.3.1 (`pveversion`)
- **Kernel:** 7.0.14-4-pve, re-checked on 7.0.14-31-pve (`uname -r`)
- **NUT:** 2.8.1, Debian package `2.8.1-5+deb13u1` (`upsd -V`)
- **Hardware:** APC Back-UPS BX950MI (USB)

These are the versions this was verified against, not hard requirements — the steps should hold across nearby Proxmox and NUT releases, but the killpower specifics are worth re-checking if your NUT major version differs (the `allow_killpower` runtime-flag approach here is current as of NUT 2.8.x).

---

## Contents

1. [How it fits together](#1-how-it-fits-together)
2. [Prerequisites](#2-prerequisites)
3. [Install NUT](#3-install-nut)
4. [Find the right driver](#4-find-the-right-driver)
5. [ups.conf — define the UPS](#5-upsconf--define-the-ups)
6. [upsd.conf — the server](#6-upsdconf--the-server)
7. [upsd.users — logins](#7-upsdusers--logins)
8. [upsmon.conf — the shutdown rules](#8-upsmonconf--the-shutdown-rules)
9. [killpower — switching the UPS off](#9-killpower--switching-the-ups-off)
10. [Start everything](#10-start-everything)
11. [Check it's talking](#11-check-its-talking)
12. [Monthly battery self-test](#12-monthly-battery-self-test)
13. [Troubleshooting](#13-troubleshooting)
14. [Optional: a second machine on the same UPS](#14-optional-a-second-machine-on-the-same-ups)
15. [Proxmox specifics](#15-proxmox-specifics)

---

## 1. How it fits together

NUT isn't one program, it's three, and understanding that up front saves you a lot of head-scratching later — because when something breaks, it's almost always one of the three not talking to the next.

| Piece | What it does |
|---|---|
| **Driver** (`usbhid-ups` for USB APC units) | Talks to the UPS over USB, feeds its readings to `upsd` |
| **Server** (`upsd`) | Collects the driver's data, serves it to anything that asks |
| **Monitor** (`upsmon`) | Watches `upsd`, decides when to trigger the shutdown |

The chain during an outage looks like this:

```
Power goes out
  → driver sees the UPS switch to battery, reports "OB" (on battery) to upsd
  → upsmon polls upsd, sees OB
  → battery drops to the low threshold → UPS reports "LB" (low battery)
  → upsmon runs the shutdown command
  → host shuts down cleanly
  → killpower cuts the UPS output so it doesn't drain to zero
```

Three links, three things you can test independently: does the host see the UPS at all, does the monitor notice a state change, and does the full shutdown-plus-killpower sequence complete in order. The last one is the one people skip and the one that actually matters.

---

## 2. Prerequisites

- A USB-connected UPS (this assumes APC — other brands just mean a different driver name in step 4)
- Root or sudo on the host
- The USB cable actually plugged in — separate from the power cable

Before touching NUT, confirm the machine sees the UPS at the USB level:

```bash
lsusb
```

You want a line mentioning the maker — `American Power Conversion` for APC. If it's not there, the USB side isn't connected properly, and nothing downstream will work until it is.

---

## 3. Install NUT

On Proxmox (Debian-based):

```bash
apt update
apt install nut
```

That pulls in both `nut-server` and `nut-client`. Run it directly on the Proxmox host — not in an LXC or VM. It needs raw USB access, and passing that through to a container is more hassle than it's worth for this.

Then tell NUT which role this machine plays. File: `/etc/nut/nut.conf`

```ini
MODE=standalone
```

The package ships with `MODE=none`, which means "NUT is not configured, don't run it". `nut.conf(5)` marks `MODE` as required, and the shutdown hook NUT installs (`/usr/lib/systemd/system-shutdown/nutshutdown`) reads this file too, so set it before anything else. `standalone` is right for one UPS protecting this one host. If you later let other machines read this UPS over the network (section 14), switch it to `netserver`.

---

## 4. Find the right driver

```bash
nut-scanner -U
```

For pretty much any USB APC unit the answer is `usbhid-ups`, but check rather than assume — the scanner will print the driver name and a port value. Older serial APC units use `apcsmart` instead, and other brands differ entirely.

---

## 5. ups.conf — define the UPS

File: `/etc/nut/ups.conf`

Add at the bottom:

```ini
[apc]
    driver = usbhid-ups
    port = auto
    desc = "APC Back-UPS BX950MI"
    override.battery.charge.low = 45
    allow_killpower = 1
```

`[apc]` is the name this UPS goes by everywhere else in the config — pick it once and stay consistent, because a mismatch here is a classic "why won't it work" bug later.

Two lines are worth calling out. `override.battery.charge.low = 45` tells NUT to treat 45% as the low-battery mark instead of waiting for the UPS's own (often much lower) threshold — that gives the host more runway to shut down properly before the battery's actually in trouble. And `allow_killpower = 1` permits NUT to power the UPS fully off at the end of shutdown, which the killpower service in step 9 relies on.

---

## 6. upsd.conf — the server

File: `/etc/nut/upsd.conf`

```ini
LISTEN 127.0.0.1 3493
```

Localhost only — the server will only answer programs on this same machine. That's what you want for a standalone setup; it's simpler and it isn't exposing anything to the network. Only widen this if you set up the optional second machine in section 14, and even then, scope it to a trusted subnet rather than throwing it open.

---

## 7. upsd.users — logins

File: `/etc/nut/upsd.users`

```ini
[admin]
    password = choose_a_strong_password
    actions = SET
    instcmds = ALL

[upsmon]
    password = choose_a_different_strong_password
    upsmon primary
```

Swap in real passwords, different ones for each, and note them somewhere — they come up again in the next two steps.

`admin` is the account you'll use by hand for testing and manual commands. `upsmon` is what the monitor uses internally. `upsmon primary` marks this host as the one responsible for triggering shutdown, as opposed to just observing another host's UPS.

Then lock the file down, since it holds passwords:

```bash
chmod 640 /etc/nut/upsd.users
```

---

## 8. upsmon.conf — the shutdown rules

File: `/etc/nut/upsmon.conf`

This is the important one — it defines what actually happens when the power's out.

```ini
MONITOR apc@localhost 1 upsmon choose_a_different_strong_password primary

MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POWERDOWNFLAG "/etc/killpower"
POLLFREQ 5
POLLFREQALERT 5
HOSTSYNC 15
DEADTIME 15
FINALDELAY 5
```

The password in the `MONITOR` line has to match the `upsmon` password from step 7 exactly — get it wrong and the monitor can't log in to watch the UPS.

The lines that matter most:

| Directive | What it controls |
|---|---|
| `MONITOR apc@localhost 1 ... primary` | The `1` is how many power supplies this UPS represents (one, for a single UPS); `primary` means this host owns the shutdown call |
| `SHUTDOWNCMD` | The literal command run when it's time to go down — `shutdown -h +0` is immediate |
| `POWERDOWNFLAG` | Path to a marker file `upsmon` drops right before shutdown, so the system remembers to also switch the UPS off |
| `DEADTIME` | How many seconds without contact before the UPS is declared unreachable — set it too low and a brief USB hiccup can trigger a false shutdown |
| `FINALDELAY` | Grace period before shutdown actually fires once triggered |

---

## 9. killpower — switching the UPS off

Here's the problem this solves. Without it, the host shuts down fine — but the UPS just keeps running on battery, powering nothing, until it drains flat. If the outage is still going at that point, recovery is messier than it needs to be. Killpower tells the UPS to switch itself off once the host is down, so when mains power returns the UPS wakes up fresh and the host cold-boots clean.

For USB APC units there's a wrinkle: the driver needs the `allow_killpower` flag set at runtime before the UPS will honour the kill command, and that flag doesn't reliably survive a driver restart. The fix is a small service that re-sets the flag every time the driver comes up — with a retry loop, because the UPS isn't always ready to answer the instant the driver starts.

Create `/etc/systemd/system/nut-killpower.service`:

```ini
[Unit]
Description=Set NUT allow_killpower flag
After=nut-driver@apc.service
PartOf=nut-driver@apc.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c '\
for i in $(seq 1 30); do \
  OUT=$(/usr/bin/upsrw -s driver.flag.allow_killpower=1 -u admin -p choose_a_strong_password apc@localhost 2>&1); \
  RC=$?; \
  logger -t nut-killpower "attempt $i: rc=$RC output=$OUT"; \
  if [ "$RC" -eq 0 ]; then break; fi; \
  sleep 2; \
done'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target nut-driver@apc.service
```

Use your real `admin` password in the `ExecStart` line. Because the file now holds a password, make it readable by root only (unit files are world-readable by default), then enable it:

```bash
chmod 600 /etc/systemd/system/nut-killpower.service
systemctl daemon-reload
systemctl enable --now nut-killpower.service
```

Check that the flag actually took:

```bash
upsc apc@localhost driver.flag.allow_killpower   # should print 1
journalctl -t nut-killpower -b                    # one "rc=0 output=OK" line
```

A first attempt failing with `Connection refused` and the second one succeeding is normal on boot — that's the retry loop doing its job.

The `PartOf` and `After` tie this to the driver's lifecycle, so it re-runs whenever the driver restarts — which is exactly when the flag would otherwise get lost. It's a bit inelegant with the 30-attempt loop, but it's dependable, and dependable is what you want from the one piece you only find out failed during an actual blackout.

---

## 10. Start everything

```bash
systemctl enable nut-server nut-client
systemctl start nut-server nut-client
```

---

## 11. Check it's talking

```bash
upsc apc@localhost
```

You should get a full readout. The fields worth eyeballing:

```
battery.charge: 100
battery.runtime: <seconds>
ups.status: OL
device.mfr: American Power Conversion
device.model: Back-UPS BX950MI
```

`ups.status: OL` is "on line" — mains fine, UPS idling. That's the healthy resting state.

**Testing it, safest first:**

The harmless test is to pull the UPS plug from the *wall* (not the host from the UPS). The host stays up on battery; `ups.status` should flip to `OB`. Plug it back in and it returns to `OL`. That confirms detection works without triggering anything.

The full test actually runs the shutdown, so only do it when you're ready for the host to go down:

```bash
upsmon -c fsd
```

That fires the complete sequence exactly as a real outage would — shutdown triggers, killpower cuts output, and the host should cold-boot clean when power's back. Worth doing once, deliberately, so you've seen the whole chain work end to end rather than trusting it on paper.

---

## 12. Monthly battery self-test

UPS batteries degrade quietly, and the day you want to discover a dead battery is any day except during a real outage. A scheduled self-test forces a brief real discharge to check actual capacity.

Put it in its own cron file:

```bash
cat > /etc/cron.d/ups-selftest <<'CRON'
# 1st of every month, 10:00 — quick battery self-test
0 10 1 * * root /usr/bin/upscmd -u admin -p choose_a_strong_password apc@localhost test.battery.start.quick
CRON
chmod 600 /etc/cron.d/ups-selftest
```

Two choices here are deliberate:

- **`chmod 600`**, because the line contains the admin password.
- **Daytime, not 3am.** A battery test briefly moves the load onto the battery. If the battery has quietly died, the host can lose power mid-test — and on a Proxmox box the small hours are usually when backups run (vzdump, PBS jobs, ZFS scrubs). Run the test at an hour when you're likely to be around and nothing heavy is writing to disk.

Check how it went whenever:

```bash
upsc apc@localhost ups.test.result
```

Results read as `Done and passed`, `Done and warning`, or `In progress`.

---

## 13. Troubleshooting

| Symptom | Likely cause |
|---|---|
| `upsc` returns "Data stale" | Driver isn't running — check `upsdrvctl status`, reseat the USB cable |
| `Connection failure: Connection refused` | `upsd` isn't running, or wrong bind address in `upsd.conf` |
| Driver won't claim the device | Something else is holding the USB port — commonly a leftover `apcupsd`; `apt remove apcupsd` if you're migrating from it |
| Shutdown triggers but UPS never powers off | killpower didn't run, or `POWERDOWNFLAG` path doesn't match between `upsmon.conf` and the service |
| Host doesn't boot back when power returns | Check the UPS's own auto-restart-on-AC setting (varies by model, sometimes a firmware/physical option on the unit) |
| Boot log shows an "ordering cycle" note involving `nut-driver@apc` and `nut-server` | systemd broke a dependency loop on stop; usually harmless, but worth confirming both come up cleanly after a reboot with `systemctl status nut-server nut-driver@apc.service` |

Messages that look alarming but are harmless:

| Message | Meaning |
|---|---|
| `Init SSL without certificate database` (from `upsc`, `upsrw`) | The client was built with SSL support and found no certificate store. Fine on localhost and a trusted LAN |
| `upsnotify: failed to notify about state 2: no notification tech defined` | NUT tried to tell a service manager about its state and has no supported method; it says it once and stops |
| `send_to_all: write ... failed ... Broken pipe` at shutdown | The driver tried to talk to `upsd` after it had already stopped. Normal during a reboot |
| `battery.mfr.date: 2001/01/01` | Many APC units report a placeholder date. Write the real install date on the battery instead |
| `nut-killpower`: `attempt 1: rc=1 ... Connection refused` then `attempt 2: rc=0 output=OK` | The retry loop from section 9 working as intended |

When you're stuck, this is the command that usually names the actual problem — the last handful of lines tend to spell it out:

```bash
journalctl -u nut-server -u nut-monitor -u nut-driver@apc -n 30
```

(`nut-client` is an alias of `nut-monitor`, so `journalctl -u nut-client` shows nothing on current Debian packages.)

A quick health check of the whole chain, read-only:

```bash
systemctl is-active nut-driver@apc nut-server nut-monitor nut-killpower
upsc apc@localhost ups.status                       # OL
upsc apc@localhost driver.flag.allow_killpower      # 1
upsc apc@localhost ups.test.result                  # Done and passed
upsc -c apc@localhost                               # who is monitoring
ls /usr/lib/systemd/system-shutdown/nutshutdown     # the hook that runs killpower
```

---

## 14. Optional: a second machine on the same UPS

> **Status: written from the NUT man pages and the primary-side config above, not yet run end to end on a second host.** Test it with the wall-plug test from section 11 before you trust it.

If a second machine (another Proxmox node, a NAS, a mini PC) is plugged into the same UPS but only one of them can have the USB cable, the USB host becomes the **primary** and the others become **secondaries**. A secondary is not just watching: when the battery runs low it shuts *itself* down too, and the primary waits for it before going down and cutting the power.

### On the primary (the host with the USB cable)

1. Switch the mode, because `upsd` is now going to answer the network. `/etc/nut/nut.conf`:

   ```ini
   MODE=netserver
   ```

2. Listen on the LAN address as well as localhost — name the address, don't use `0.0.0.0`. `/etc/nut/upsd.conf`:

   ```ini
   LISTEN 127.0.0.1 3493
   LISTEN 192.168.1.10 3493
   ```

3. Add a login for the secondaries. `/etc/nut/upsd.users`:

   ```ini
   [secondary]
       password = another_strong_password
       upsmon secondary
   ```

   The `upsmon secondary` line is required: it grants the rights a remote `upsmon` needs to log in and follow the UPS (`upsd.users(5)`). A user with only a password can read values with `upsc` but cannot act as a monitor. Keep one `[name]` section per user — a duplicated section is easy to create by pasting twice and confusing to debug.

4. Allow port 3493 from the secondaries only. With the Proxmox firewall enabled, add a host rule (Datacenter or node → Firewall → Add: direction `in`, action `ACCEPT`, protocol `tcp`, dest. port `3493`, source = the secondary's IP). Without a firewall, any machine on the LAN can at least try to log in.

5. Apply:

   ```bash
   systemctl restart nut-server
   ss -ltnp | grep 3493        # both addresses should be listed
   ```

### On each secondary

```bash
apt install nut-client
```

`/etc/nut/nut.conf`:

```ini
MODE=netclient
```

`/etc/nut/upsmon.conf`:

```ini
MONITOR apc@192.168.1.10 1 secondary another_strong_password secondary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
DEADTIME 15
```

```bash
chmod 640 /etc/nut/upsmon.conf
systemctl enable --now nut-monitor
upsc apc@192.168.1.10 ups.status      # OL
```

Back on the primary, `upsc -c apc@localhost` should now list the secondary's IP next to `127.0.0.1`.

### What happens during an outage

```
LB (or charge < battery.charge.low) on the primary
  → primary sets FSD on the UPS
  → each secondary sees FSD, shuts itself down, its upsmon logs out
  → primary waits for them (at most HOSTSYNC seconds)
  → primary shuts down, killpower runs, the UPS cuts its output after ups.delay.shutdown
```

Two timing traps, both worse when the secondary is a Proxmox node with guests to stop:

- The power cut does not wait for the secondary to *finish*, only to log out. Measure the secondary's real shutdown time (section 15 shows how) and compare it with the primary's own shutdown time plus `ups.delay.shutdown` (`upsc apc ups.delay.shutdown`; 20 s on the BX950MI). If the secondary is slower, raise the delay — on units that expose it as writable (`upsrw apc@localhost` lists it): `upsrw -s ups.delay.shutdown=120 -u admin -p ... apc@localhost`.
- Put any machine that holds backups (a PBS VM, a NAS) on the side that goes down *first and cleanest*. A half-written backup datastore is worse than a missed backup.

### Watch-only clients

Home Assistant's NUT integration, Uptime Kuma, a Grafana exporter and so on only read values. Give them their own user (with `upsmon secondary` if the tool asks for it) and nothing more — never reuse `admin`.

---

## 15. Proxmox specifics

The steps above work on any Debian box. These are the parts that are particular to a Proxmox host.

### How long does the host take to shut down?

When NUT runs `shutdown -h`, Proxmox first stops every guest (`pve-guests.service`), in reverse startup order, waiting for each one. That time comes out of your battery. Measure it from the last clean reboot instead of guessing:

```bash
journalctl -b -1 --no-pager | grep -E "Stopping pve-guests|Stopped pve-guests|Reached target shutdown.target"
```

Example from the host this guide was written on (4 VMs and 5 LXCs running):

```
11:45:55  Stopping pve-guests.service - PVE guests...
11:46:53  Stopped pve-guests.service - PVE guests.        ← 58 s for the guests
11:47:10  Reached target shutdown.target - System Shutdown. ← 75 s in total
```

Then compare with what the battery has left at the trigger point. `upsc apc` shows `battery.runtime` (seconds at the current load) and `battery.runtime.low`. With `override.battery.charge.low = 45`, the UPS still has roughly 45% of its runtime when the shutdown starts — on a lightly loaded 950 VA unit that is many minutes, far more than 75 s. The margin matters when the battery is old: runtime estimates get optimistic as batteries age, so check `ups.test.result` from the monthly test and re-check this sum after a battery swap or a big change in load.

### Make guests stop cleanly and quickly

- **Install the QEMU guest agent in every VM** and enable it (`qm set <vmid> --agent enabled=1`). Without it, Proxmox can only send an ACPI power-button press, which some guests ignore — then it waits for the full timeout.
- **Set a startup order** (VM → Options → Start/Shutdown order). Shutdown runs in reverse, so give infrastructure such as DNS, the reverse proxy and storage/backup VMs a *low* order: they start first and stop last.
- **Mind the shutdown timeout.** A guest that hangs holds up everything behind it. Set a per-guest `down` timeout (Start/Shutdown order → Shutdown timeout) for the slow ones so one stuck VM can't eat the battery.

Check what you have:

```bash
for id in $(qm list | awk 'NR>1{print $1}'); do echo "VM $id: $(qm config $id | grep -E '^(agent|startup|onboot):' | tr '\n' ' ')"; done
for id in $(pct list | awk 'NR>1{print $1}'); do echo "CT $id: $(pct config $id | grep -E '^(startup|onboot):' | tr '\n' ' ')"; done
```

### Coming back up

Killpower only helps if the host turns itself back on when the UPS restarts. That is a **BIOS/UEFI setting**, usually called *Restore on AC power loss*, *AC back* or *After power failure*: set it to **Power On** (not *Last state* — the last state was "off", because NUT shut it down). Then set `onboot: 1` on the guests that should start by themselves.

### Notifications

`NOTIFYMSG` lines in `upsmon.conf` only change the text; by default upsmon just writes to syslog and runs `wall`. If you want to hear about it (Telegram, email, ntfy), you need a `NOTIFYCMD` script plus `NOTIFYFLAG <event> SYSLOG+WALL+EXEC` for the events you care about (`ONBATT`, `ONLINE`, `LOWBATT`, `FSD`, `COMMBAD`, `REPLBATT`). Until you add that, the only trace of a power cut is in `journalctl -u nut-monitor`.

---

## Notes for your own setup

- Confirm the driver string with `nut-scanner -U` rather than assuming `usbhid-ups`
- If you bind `upsd` to anything beyond localhost, firewall port 3493 to trusted hosts only
- Every password here is a placeholder — swap in real ones, and don't commit the real `upsd.users` to a public repo (keep a redacted `.example` copy instead)

---

*Built and running on a Proxmox host with an APC Back-UPS BX950MI. The full shutdown chain — detection, graceful shutdown, and killpower — has been verified against a real power outage, and the monthly battery self-test runs on schedule.*
