# ~/homelab

My favorite test for a headless server is to close the terminal. If the service disappears with my SSH session, I’ve built a very expensive shell script.

![BIFROST connects the Arch workstation ODINFORCE, the Debian server ASGARD, the Mac STARK and the ESP8266 watchdog HEIMDALL](https://github.com/hxr4/hxr4/raw/main/homelab/topology.svg)

I use **ODINFORCE** for Linux experiments and **STARK** for native macOS work. **ASGARD** runs the services I want to keep using when I shut a laptop. **BIFROST** extends the LAN they share. **HEIMDALL** is the USB-powered watchdog. The diagram shows roles and connectivity, with cabling and addresses omitted.

[Session lifetime](#what-survives-logout) · [Watchdog](#what-can-a-watchdog-still-see) · [Arch setup](#booting-without-a-usb-stick) · [Storage](#when-is-a-disk-usable) · [Back to my profile](https://github.com/hxr4)

## What survives logout?

**ASGARD** · Debian 13 · headless

I administer the server with SSH keys and use Tailscale for private access. A dashboard runs as a user service under systemd. The interesting part is the lifetime of the user manager. With lingering enabled, systemd can start it at boot and keep it around after logout.

| Check | Observation | What that tells me |
| --- | --- | --- |
| Inspect the service | Enabled and active | The service was running and configured to start automatically. |
| Inspect the account | `Linger=yes` | The user manager can run independently of a login session. |
| Close the deployment SSH connection and request the dashboard again | Authenticated request returned `HTTP 200` | The dashboard still answered after that connection closed. |

That last check only covers a disconnect. To verify cold boot, I’d restart ASGARD during a maintenance window and request the dashboard from a second device **before opening SSH**. Logging in first could hide the very problem I’m looking for.

<details>
<summary>Read-only checks for a systemd user service</summary>

Set `unit` to the name of the service you want to inspect. Run these as the account that owns it.

~~~sh
unit=example.service
systemctl --user is-enabled "$unit"
systemctl --user is-active "$unit"
loginctl show-user "$(id -un)" --property=Linger
~~~

Repeat an ordinary application request from another device after disconnecting. A running process can still be unable to serve a request.

</details>

## What can a watchdog still see?

**HEIMDALL** · ESP8266 · independent network watchdog

I put the probes on an ESP8266 because ASGARD is one of the things I want to watch. The board samples the router, BIFROST, ASGARD and an internet endpoint over ICMP. ASGARD collects authenticated telemetry in SQLite and serves the dashboard over Tailscale. HEIMDALL has its own USB power adapter so I can switch off the server and leave the probes running.

| Check | Observation | What that tells me |
| --- | --- | --- |
| Run from a separate USB adapter | 7h 25m of uninterrupted runtime, 445 heartbeats | The longest recorded heartbeat gap was 60.010s. |
| Compare ICMP requests with replies | 6,673 replies out of 6,675 requests | About 0.03% aggregate packet loss across the sampled paths. |
| Inspect free heap during the trial | 29,920–30,368 bytes | The readings stayed within a 448-byte range during the observed interval. |
| Read the stored checkpoint after power returned | The trial was marked interrupted and its counters survived | I can recover the last checkpoint and see that the watchdog restarted. |

HEIMDALL also receives a signed snapshot of ASGARD’s available root storage. I temporarily interrupted the collector connection and saw the stored reading marked stale, then refreshed when the connection returned. FRIDAY, a Telegram bot on ASGARD, can query the same monitoring data.

The 24-hour run ended early. I’d repeat it with the board on its own adapter and compare the resulting checkpoint. During a whole-house power loss, HEIMDALL loses power too. The last saved heartbeat and the next successful connection give me bounds on the interruption.

<details>
<summary>Read the standalone trial from the serial console</summary>

Open the ESP8266 serial console at 115200 baud and send:

~~~text
soak status
~~~

The saved result includes elapsed time, Wi-Fi availability, heap range, heartbeat counts and replies per target. During a running trial, the board saves a checkpoint every five minutes. An interrupted result can therefore lag the last actual probe.

</details>

## Booting without a USB stick

**ODINFORCE** · Arch Linux · GNOME on Wayland

I installed Arch without a USB installer and configured UEFI boot manually. Three checks tell me what the machine is actually using today.

~~~sh
test -d /sys/firmware/efi && echo UEFI
findmnt -rn -t btrfs -o TARGET,FSROOT
zramctl -o NAME,ALGORITHM,DISKSIZE
~~~

~~~text
UEFI
/ /@
/home /@home
NAME       ALGORITHM DISKSIZE
/dev/zram0 zstd          7.5G
~~~

- **Btrfs** — the system and home directory live in separate subvolumes. I can snapshot the root subvolume without including my home directory. A snapshot on the same disk still shares its failure risk.
- **zram** — `swapon --show` confirms the compressed device is active as swap. The 7.5G figure is its logical capacity. Actual RAM use depends on what gets written and how well it compresses.

## When is a disk usable?

**STARKVAULT** · planned storage on ASGARD

Both drives passed their SMART health checks. The 1 TB data drive was unmounted at the last inspection, so I left free space **unknown**. A healthy disk, a mounted filesystem and a recoverable copy answer three different questions.

Before I count that space as available, I want to verify the mount after a restart, check access as the service account and restore a test file from a separate backup. The last step is the one I’d want to have rehearsed if a drive actually failed.
