# NUT + APC UPS on Proxmox: Graceful Shutdown on Power Loss

How to make a USB-connected APC UPS shut a Proxmox host down cleanly on power loss, then switch the UPS off so everything restarts clean when power returns. Tested on a real outage with an APC Back-UPS BX950MI.

This covers the standalone case: the UPS is plugged into the host that monitors it. Section 14 covers sharing the UPS with other machines, section 15 the Proxmox-specific parts. Proxmox clusters (HA, quorum) are not covered.

## Tested on

- **Proxmox VE:** 9.2.4, re-checked on 9.3.1
- **Kernel:** 7.0.14-4-pve, re-checked on 7.0.14-31-pve
- **NUT:** 2.8.1 (Debian package `2.8.1-5+deb13u1`)
- **Hardware:** APC Back-UPS BX950MI (USB)

Nearby versions should work. If your NUT major version differs, re-check the killpower part (section 9), which relies on NUT 2.8.x behaviour.

---

## Contents

1. [How it fits together](#1-how-it-fits-together)
2. [Prerequisites](#2-prerequisites)
3. [Install NUT](#3-install-nut)
4. [Find the driver](#4-find-the-driver)
5. [ups.conf](#5-upsconf)
6. [upsd.conf](#6-upsdconf)
7. [upsd.users](#7-upsdusers)
8. [upsmon.conf](#8-upsmonconf)
9. [killpower](#9-killpower)
10. [Start the services](#10-start-the-services)
11. [Check and test](#11-check-and-test)
12. [Monthly battery self-test](#12-monthly-battery-self-test)
13. [Troubleshooting](#13-troubleshooting)
14. [Optional: a second machine on the same UPS](#14-optional-a-second-machine-on-the-same-ups)
15. [Proxmox specifics](#15-proxmox-specifics)

---

## 1. How it fits together

NUT is three programs. When something breaks, it is usually one of them not talking to the next.

| Piece | Job |
|---|---|
| **Driver** (`usbhid-ups`) | Reads the UPS over USB and passes the data to `upsd` |
| **Server** (`upsd`) | Serves that data to clients |
| **Monitor** (`upsmon`) | Watches `upsd` and triggers the shutdown |

During an outage:

```
Power goes out
  → driver reports OB (on battery)
  → upsmon sees OB
  → battery hits the low threshold, UPS reports LB (low battery)
  → upsmon runs the shutdown command
  → host shuts down
  → killpower turns the UPS output off
```

Test each step separately: the host sees the UPS, the monitor notices a state change, and the full shutdown plus killpower completes. The last test is the one people skip.

---

## 2. Prerequisites

- A USB-connected UPS (this guide uses APC; other brands need a different driver)
- Root on the host
- The USB data cable plugged in

Check that the host sees the UPS:

```bash
lsusb
```

Look for `American Power Conversion`. If it is missing, fix the USB connection first.

---

## 3. Install NUT

```bash
apt update
apt install nut
```

This installs `nut-server` and `nut-client`. Install it on the Proxmox host itself, not in a VM or LXC, because it needs direct USB access.

Set the mode in `/etc/nut/nut.conf`:

```ini
MODE=standalone
```

The package ships with `MODE=none` (not configured). `nut.conf(5)` marks `MODE` as required, and NUT's shutdown hook also reads it. Use `standalone` for one UPS protecting one host, or `netserver` if other machines will read the UPS (section 14).

---

## 4. Find the driver

```bash
nut-scanner -U
```

USB APC units almost always use `usbhid-ups`. Older serial APC units use `apcsmart`.

---

## 5. ups.conf

Add to `/etc/nut/ups.conf`:

```ini
[apc]
    driver = usbhid-ups
    port = auto
    desc = "APC Back-UPS BX950MI"
    override.battery.charge.low = 45
    allow_killpower = 1
```

- `[apc]` is the UPS name used in every other file. Keep it the same everywhere.
- `override.battery.charge.low = 45` treats 45% as low battery instead of the UPS's own, much lower default. This leaves time for a clean shutdown.
- `allow_killpower = 1` lets NUT turn the UPS off at the end of shutdown (section 9).

---

## 6. upsd.conf

`/etc/nut/upsd.conf`:

```ini
LISTEN 127.0.0.1 3493
```

Localhost only. Add a LAN address only if you set up section 14, and firewall it.

---

## 7. upsd.users

`/etc/nut/upsd.users`:

```ini
[admin]
    password = choose_a_strong_password
    actions = SET
    instcmds = ALL

[upsmon]
    password = choose_a_different_strong_password
    upsmon primary
```

Use two different real passwords. You need them again in sections 8, 9 and 12.

- `admin` is for manual commands and tests.
- `upsmon` is used by the monitor. `upsmon primary` makes this host responsible for the shutdown.

```bash
chmod 640 /etc/nut/upsd.users
```

---

## 8. upsmon.conf

`/etc/nut/upsmon.conf`:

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

The password in `MONITOR` must match the `upsmon` password in `upsd.users`.

| Directive | Meaning |
|---|---|
| `MONITOR ... 1 ... primary` | One power supply from this UPS; this host owns the shutdown |
| `SHUTDOWNCMD` | Command run at shutdown time |
| `POWERDOWNFLAG` | File written before shutdown so the UPS is also turned off |
| `DEADTIME` | Seconds without contact before the UPS counts as lost. Too low and a USB glitch can cause a false shutdown |
| `FINALDELAY` | Seconds to wait before running `SHUTDOWNCMD` |

---

## 9. killpower

Without killpower, the host shuts down but the UPS keeps running on battery until it is empty. With it, the UPS turns off after the host is down, and restarts cleanly when power returns.

`allow_killpower = 1` in `ups.conf` sets the flag when the driver starts, but on this USB APC unit the flag was lost after driver restarts, so it is set twice on purpose. This service sets it every time the driver starts, retrying until the UPS answers.

`/etc/systemd/system/nut-killpower.service`:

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

Put the real `admin` password in `ExecStart`. The file now contains a password, so restrict it:

```bash
chmod 600 /etc/systemd/system/nut-killpower.service
systemctl daemon-reload
systemctl enable --now nut-killpower.service
```

Check:

```bash
upsc apc@localhost driver.flag.allow_killpower   # 1
journalctl -t nut-killpower -b                    # ends with rc=0 output=OK
```

A `Connection refused` on the first attempt at boot is normal.

`chmod 600` only stops other users reading the file. Any local user can still see the command line, password included, with `systemctl show nut-killpower -p ExecStart` (checked as `nobody`), and briefly in `ps` while it runs. On a Proxmox host where only root logs in this is acceptable. If other people have shell access, don't reuse the `admin` password here.

---

## 10. Start the services

```bash
systemctl enable nut-server nut-client
systemctl start nut-server nut-client
```

---

## 11. Check and test

```bash
upsc apc@localhost
```

Key fields:

```
battery.charge: 100
battery.runtime: <seconds>
ups.status: OL
device.mfr: American Power Conversion
device.model: Back-UPS BX950MI
```

`OL` means on line power.

**Safe test:** unplug the UPS from the wall (not the host from the UPS). `ups.status` should change to `OB`. Plug it back in within a few minutes and it returns to `OL`. Nothing shuts down as long as the battery stays above the 45% threshold.

**Full test** (the host and every guest will shut down). Do it once, so you know the whole chain works before a real outage tests it for you.

Before you start:

- Be next to the host and the UPS. Not over SSH from somewhere else: if something goes wrong, someone has to press the power button.
- If you reach the host through a VPN that runs on this host (Tailscale subnet router, WireGuard in a guest), connect over the local network instead, or you lose the session when the host goes down.
- Set the BIOS option from section 15 (*Restore on AC power loss* = **Power On**) first, or the host will not come back by itself.

Steps:

1. **Unplug the UPS from the wall.** Wait until `upsc apc@localhost ups.status` shows `OB`.
2. Start the shutdown:

   ```bash
   upsmon -c fsd
   ```

3. Wait. The guests stop, the host powers off, and a little later the UPS switches its output off (lights and beeping stop).
4. **Plug the UPS back in.** Don't press anything. The UPS turns on, and the host should boot by itself and start the guests that have `onboot: 1`.

Always unplug first. Many APC units ignore the power-off command while they are on mains power. If you run `fsd` with the UPS still plugged in, the host shuts down, the UPS never turns off, and the host stays off until someone presses the power button. The BX950MI used here does this; see [NUT issue #3481](https://github.com/networkupstools/nut/issues/3481).

What it looked like here (BX950MI, 4 VMs, 5 LXCs):

| Time after `fsd` | What happened |
|---|---|
| 0 s | `upsc` shows `FSD OB` |
| ~8 s | NUT stops, killpower is sent to the UPS |
| ~70 s | All guests stopped, host powered off |
| ~3 min | UPS switches its output off |
| after plugging back in | Host boots by itself; all guests running within a minute of the host coming up |

Afterwards, check the previous boot's log:

```bash
journalctl -b -1 --no-pager | grep -E "User requested FSD|Finished systemd-poweroff"
```

---

## 12. Monthly battery self-test

A scheduled self-test catches a dead battery before an outage does.

```bash
cat > /etc/cron.d/ups-selftest <<'CRON'
# 1st of every month at 10:00
0 10 1 * * root /usr/bin/upscmd -u admin -p choose_a_strong_password apc@localhost test.battery.start.quick
CRON
chmod 600 /etc/cron.d/ups-selftest
```

- `chmod 600` because the file contains the admin password (it is still visible in `ps` while the command runs, see section 9).
- Run it in the daytime. The test puts the load on the battery; if the battery is dead the host can lose power, and at night that may hit your backup jobs (vzdump, PBS, scrubs).

Result:

```bash
upsc apc@localhost ups.test.result
```

`Done and passed`, `Done and warning` or `In progress`.

---

## 13. Troubleshooting

| Symptom | Likely cause |
|---|---|
| `upsc` says "Data stale" | Driver not running. Check `upsdrvctl status`, reseat the USB cable |
| `Connection refused` | `upsd` not running, or wrong `LISTEN` address |
| Driver cannot claim the device | Another program holds the USB port, usually `apcupsd`. Remove it |
| Host shuts down but UPS stays on | During a test: the UPS was still plugged into the wall (see section 11). Otherwise: killpower did not run, or the `POWERDOWNFLAG` path is wrong |
| Host does not boot when power returns | Check the UPS auto-restart setting and the BIOS setting in section 15 |
| "ordering cycle" between `nut-driver@apc` and `nut-server` in the boot log | Usually harmless. Confirm both are running after boot |

Harmless messages:

| Message | Meaning |
|---|---|
| `Init SSL without certificate database` | No certificate store for the client. Fine on localhost or a trusted LAN |
| `upsnotify: ... no notification tech defined` | Logged once, can be ignored |
| `send_to_all: write ... Broken pipe` at shutdown | Driver writing to an already-stopped `upsd` |
| `battery.mfr.date: 2001/01/01` | Placeholder date reported by many APC units |
| `nut-killpower` attempt 1 fails, attempt 2 OK | The retry loop working |

Logs:

```bash
journalctl -u nut-server -u nut-monitor -u nut-driver@apc -n 30
```

`nut-client` is an alias of `nut-monitor`, so `journalctl -u nut-client` shows nothing.

Health check:

```bash
systemctl is-active nut-driver@apc nut-server nut-monitor nut-killpower
upsc apc@localhost ups.status                       # OL
upsc apc@localhost driver.flag.allow_killpower      # 1
upsc apc@localhost ups.test.result                  # Done and passed
upsc -c apc@localhost                               # connected clients
ls /usr/lib/systemd/system-shutdown/nutshutdown     # shutdown hook that runs killpower
```

---

## 14. Optional: a second machine on the same UPS

> **Not yet tested on a second host.** Run the wall-plug test from section 11 before relying on it.

When several machines share one UPS, the one with the USB cable is the **primary** and the others are **secondaries**. On low battery the secondaries shut themselves down, and the primary waits for them before shutting down and turning the UPS off.

### Primary

1. `/etc/nut/nut.conf`:

   ```ini
   MODE=netserver
   ```

2. `/etc/nut/upsd.conf`, listen on a specific LAN address (not `0.0.0.0`):

   ```ini
   LISTEN 127.0.0.1 3493
   LISTEN 192.168.1.10 3493
   ```

3. `/etc/nut/upsd.users`:

   ```ini
   [secondary]
       password = another_strong_password
       upsmon secondary
   ```

   `upsmon secondary` is required for a remote `upsmon` to log in (`upsd.users(5)`). Keep only one section per user name.

4. NUT traffic, including the secondary's password, is not encrypted on the LAN. Keep it on a trusted network and allow TCP 3493 from the secondaries only (Proxmox firewall: direction `in`, `ACCEPT`, `tcp`, port `3493`, source = secondary IP).

5. Apply and check:

   ```bash
   systemctl restart nut-server
   ss -ltnp | grep 3493
   ```

### Each secondary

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

On the primary, `upsc -c apc@localhost` should now list the secondary.

### Shutdown order

```
Low battery on the primary
  → primary sets FSD
  → secondaries shut down and log out
  → primary waits up to HOSTSYNC seconds
  → primary shuts down and sends killpower to the UPS
```

- The primary waits for secondaries to log out, not to finish shutting down. Measure the secondary's shutdown time (section 15) and make sure it finishes before the UPS turns off.
- Machines holding backups (PBS, NAS) should shut down first.

### Read-only clients

Home Assistant, Uptime Kuma and similar tools only read values. Give each its own user, never `admin`.

---

## 15. Proxmox specifics

### Shutdown time

On shutdown, Proxmox stops all guests first, in reverse startup order. Measure how long that takes:

```bash
journalctl -b -1 --no-pager | grep -E "Stopping pve-guests|Stopped pve-guests|Reached target shutdown.target"
```

Example (4 VMs, 5 LXCs):

```
11:45:55  Stopping pve-guests.service - PVE guests...
11:46:53  Stopped pve-guests.service - PVE guests.        ← guests: 58 s
11:47:10  Reached target shutdown.target - System Shutdown. ← total: 75 s
```

Compare this with the battery runtime left at 45% (`upsc apc battery.runtime`). On a lightly loaded 950 VA unit that is several minutes. Re-check as the battery ages, since runtime estimates become optimistic.

### Guests

- Install and enable the QEMU guest agent in every VM (`qm set <vmid> --agent enabled=1`). Without it, some guests ignore the shutdown request and Proxmox waits for the full timeout.
- Give DNS, reverse proxy and storage/backup guests a low startup order so they start first and stop last.
- Set a shutdown timeout on slow guests so one stuck VM cannot use up the battery:

  ```bash
  qm set <vmid> --startup order=2,down=60    # VM: start order 2 (stops in reverse), wait at most 60 s
  pct set <ctid> --startup order=1,down=30   # LXC: start order 1, wait at most 30 s
  ```

Current settings:

```bash
for id in $(qm list | awk 'NR>1{print $1}'); do echo "VM $id: $(qm config $id | grep -E '^(agent|startup|onboot):' | tr '\n' ' ')"; done
for id in $(pct list | awk 'NR>1{print $1}'); do echo "CT $id: $(pct config $id | grep -E '^(startup|onboot):' | tr '\n' ' ')"; done
```

### Power-on after an outage

Set the BIOS/UEFI option *Restore on AC power loss* (or *AC back*, *After power failure*) to **Power On**, not *Last state*. Set `onboot: 1` on guests that should start automatically.

### Notifications

`NOTIFYMSG` only sets message text. To get alerts (Telegram, email, ntfy), add a `NOTIFYCMD` script and `NOTIFYFLAG <event> SYSLOG+WALL+EXEC` for events such as `ONBATT`, `ONLINE`, `LOWBATT`, `FSD`, `COMMBAD` and `REPLBATT`. Without it, power events only appear in `journalctl -u nut-monitor`.

---

## Notes

- Check the driver with `nut-scanner -U`.
- If `upsd` listens beyond localhost, firewall port 3493.
- All passwords here are placeholders. Do not commit a real `upsd.users`.

---

*Running on a Proxmox host with an APC Back-UPS BX950MI. The full chain (detection, shutdown, killpower, power-on when mains returns) was verified in a real outage and again with the wall-plug test in section 11, and the monthly self-test runs on schedule.*
