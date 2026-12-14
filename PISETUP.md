# Raspberry Pi setup, from a blank SD card

A linear walkthrough that takes a brand-new Raspberry Pi from "still in the
box" to "running BirdWatchAI Server and watching your feeder." If you've
already got Docker running on a Pi (or any Linux box) and just want to
install the app, the [README](README.md) Quick Start is the shorter path.

Total time: about 45 minutes, mostly waiting for things to flash, boot, or
download. ~15 minutes of which is actually hands-on.

> **Want the Pi to host its own Wi-Fi network for the camera?** If the camera
> can't join your existing Wi-Fi — out of range, or a network that won't take an
> IP camera — the Pi can run an access point for it while staying online through
> a second adapter. Do steps 1-5 below first, then switch to
> **[PISETUP-ACCESSPOINT.md](PISETUP-ACCESSPOINT.md)**.

## What you need

**Hardware**
- **Raspberry Pi 4 (4 GB or 8 GB)** or **Pi 5**. The 2 GB variants
  technically work but make ONNX classification slow.
- **microSD card, 32 GB or larger, class A2** (e.g. SanDisk Extreme,
  Samsung Pro Endurance). Cheap cards die fast under database write
  load — get a decent one.
- **Official USB-C power supply** for the Pi 4 / 5. Underpowered
  supplies cause random lockups under camera + AI load.
- **Network**: either an Ethernet cable to your router, or Wi-Fi
  credentials handy. Wired is more reliable for an always-on camera.
- **A camera**: any RTSP-capable IP camera (TP-Link Tapo, Reolink,
  Amcrest, etc.). The setup wizard asks for its RTSP URL later.

**Tools on your Windows PC**
- A USB SD-card reader.
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) — free,
  ~50 MB download from raspberrypi.com.

## 1. Image the SD card from Windows

1. Plug the SD card into your PC.
2. Open **Raspberry Pi Imager**.
3. Click **Choose Device** → pick the model you have (Pi 4 or Pi 5).
4. Click **Choose OS** → **Raspberry Pi OS (other)** → **Raspberry Pi OS
   Lite (64-bit)**. "Lite" matters — the full desktop OS wastes RAM the
   server could use.
5. Click **Choose Storage** → pick the SD card. **Double-check this is
   the SD card and not your laptop's main drive — Imager will erase it.**
6. Click **Next**. When it asks **"Would you like to apply OS
   customisation settings?"** → click **Edit Settings**.

   **General tab:**
   - **Set hostname**: `birdwatchai`. This becomes how you reach the Pi
     on the network: `birdwatchai.local`. (Pre-configured BirdWatchAI units
     ship with this hostname already set, and the rest of this guide
     assumes it.)
   - **Set username and password**: pick something memorable; you'll SSH
     in with these. (Pre-configured units: use the login printed on the
     quick setup sheet that came in the box.)
   - **Configure wireless LAN**: tick this if you're using Wi-Fi. Enter
     your SSID + password. Pick your Wi-Fi country (e.g. US).
   - **Set locale settings**: time zone + keyboard layout for your region.
     **Don't skip the time zone** — Pi OS defaults to `Etc/UTC` if you leave
     it blank, which makes every dashboard timestamp read several hours off
     from your wall clock. The fix later is `sudo timedatectl set-timezone
     America/New_York` (or whatever zone) + `docker compose restart birdwatch`,
     but it's much less hassle to set it here.

   **Services tab:**
   - **Enable SSH** → **Use password authentication**.

   Click **Save**.

7. Back at the prompt, click **Yes** to apply customisations, **Yes** to
   confirm erase. Wait ~5 minutes for write + verify. Eject the SD card
   when it finishes.

## 2. Boot the Pi

1. Insert the SD card into the Pi.
2. Plug in the Ethernet cable, **or** trust the Wi-Fi you configured
   above. (You can always switch later.)
3. Plug in power.
4. Wait ~2 minutes. The first boot expands the filesystem and applies
   your customisations. The Pi's activity LED will blink rapidly during
   this and settle when it's ready.

## 3. SSH in from Windows

From PowerShell or Windows Terminal:

```powershell
ssh <username>@birdwatchai.local
```

(Replace `<username>` with the username you set in Step 1, or the one on
your quick setup sheet if your Pi came pre-configured. The hostname stays
`birdwatchai.local` unless you picked a different one.)
Accept the fingerprint when prompted, enter your password.

**If `.local` doesn't resolve** (some Windows configs disable mDNS), find
the Pi's IP in your router's admin page (look for the hostname you set),
then `ssh <username>@<that IP>`.

### If SSH shouts "REMOTE HOST IDENTIFICATION HAS CHANGED!"

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!      @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
...
Offending ECDSA key in C:\Users\you/.ssh/known_hosts:9
Host key verification failed.
```

The wording is alarming on purpose, but on a fresh setup it's almost
always benign. A Pi generates brand-new SSH host keys the first time it
boots a new image. Your PC remembers the *old* keys under the same name,
sees different ones, and refuses to connect. You'll hit this if you've
re-imaged the SD card, swapped in a different Pi, or reused a hostname
(`birdwatchai.local`) that some other machine used to answer to.

Tell your PC to forget the old keys for that name:

```powershell
ssh-keygen -R birdwatchai.local
```

(Use the same hostname — or IP — you're actually connecting to. If you've
connected both ways, run it once for each: `ssh-keygen -R 192.168.1.42`.)

Then connect again. You'll get the normal first-time
`Are you sure you want to continue connecting?` prompt — type `yes`.

**Before you type `yes`, check the fingerprint.** Compare the
`SHA256:...` string SSH shows you against what the Pi itself reports. If
you have a keyboard and monitor on the Pi, or you're already in over
Ethernet, run there:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The `SHA256:` part should match exactly. On a home network this is
belt-and-braces, but it's the one step that separates "I re-imaged my Pi"
from the man-in-the-middle attack the warning is actually about — so if
the fingerprints *don't* match and you didn't re-image, stop and figure
out why.

### If Wi-Fi didn't come up on first boot

Pi Imager's Wi-Fi pre-config doesn't always survive Bookworm's switch to
NetworkManager — you might tick the Wi-Fi box and still find the Pi
unreachable. The reliable recovery: **plug in Ethernet temporarily**, SSH
in over the wire, then set up Wi-Fi from the Pi shell with the built-in
TUI:

```bash
sudo nmtui
```

In the menu: **Activate a connection** → pick your SSID → enter the
Wi-Fi password → OK → Back → Quit. Takes ~30 seconds. Then verify with
`nmcli device status` — `wlan0` should show `connected` with your SSID.
At that point you can unplug Ethernet and the Pi keeps going on Wi-Fi;
NetworkManager remembers the connection across reboots.

**If "Activate a connection" lists no Wi-Fi networks at all** — just your
wired connection, or an empty list — the radio itself is off. Nothing
errors out; the networks simply aren't there. Two causes, check them in
this order.

**1. The Wi-Fi radio is switched off in NetworkManager.** Back out to
nmtui's main menu → **Radio** → look at the **Wi-Fi** line. If it offers
**Turn Wi-Fi on** (i.e. it's currently disabled), select it. Then **Back**
→ **Activate a connection**, and your SSID should be listed. Fresh Pi OS
Lite images ship with the radio disabled more often than you'd expect.

CLI equivalent, if you'd rather not use the TUI:

```bash
nmcli radio wifi on
```

**2. The Wi-Fi country code isn't set.** If the radio is on and the list
is *still* empty:

```bash
sudo raspi-config nonint do_wifi_country US   # or your country code
sudo nmcli device wifi list                   # should now list networks
```

Pi radios refuse to scan until a regulatory domain is registered, and a
missing country code is often what left the radio blocked in the first
place — so if the Radio menu won't stay on, set the country code and try
again. To see the block directly:

```bash
rfkill list wifi          # want "Soft blocked: no"
sudo rfkill unblock wifi  # clears a soft block manually
```

## 4. Update the OS and install git

Once you're at the Pi's prompt:

```bash
sudo apt update && sudo apt upgrade -y && sudo apt install -y git
```

Takes 2-5 minutes depending on how stale the image was. (Raspberry Pi OS
Lite doesn't ship with `git` — we install it now so the BirdWatchAI
clone step works.)

## 5. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo reboot
```

The reboot is what lets you run `docker` without `sudo`. It's faster than
logging out + back in.

The SSH session will drop. Wait ~30 s and reconnect:

```powershell
ssh <username>@birdwatchai.local
```

## 6. Install BirdWatchAI Server

```bash
git clone https://github.com/JoeBarraco/birdwatchai-server-releases.git ~/birdwatch
cd ~/birdwatch
docker compose up -d
```

The first `docker compose up -d` pulls the ~600 MB image from
GitHub Container Registry. On Wi-Fi that's typically 1-5 minutes;
on a fast Ethernet connection well under a minute. When it's done:

```bash
docker ps
```

Should list a container named `birdwatch` with status `Up X seconds`.

## 7. Open the dashboard

In your browser, on the same network:

```
http://birdwatchai.local:8080
```

(Or `http://<pi-ip>:8080` if `.local` doesn't resolve.)

> **Can't reach the dashboard, or don't know the Pi's IP?** The Pi is headless,
> so there's no screen to read the address off. Download **BirdWatchFinder** — a
> double-click tool (Windows) that scans your network, finds every BirdWatchAI
> server on it, and hands you a clickable link to the dashboard. No IP hunting,
> no typing. See **[FIND-SERVER.md](FIND-SERVER.md)** for the download and a
> PowerShell / macOS / Linux alternative.

You'll land on the **First-time setup wizard**. The card on top says
"👋 First-time setup" and points you at `/setup` — click **Start setup**.

## 8. Run the setup wizard

The wizard walks through:

- **Welcome** — quick orientation.
- **Camera** — paste your camera's RTSP URL. For TP-Link Tapo, the
  format is `rtsp://username:password@cameraip/stream2`. **Use
  `stream2`, not `stream1`** — `stream1` is 2K and saturates Wi-Fi,
  causing h264 corruption. `stream2` is 720p and reliable.
  **Don't know the camera's IP?** **BirdWatchFinder** (see
  [FIND-SERVER.md](FIND-SERVER.md)) also scans for Tapo / ONVIF cameras and
  prints their IP addresses. First set the camera's `username`/`password` in
  the Tapo app under **Advanced Settings → Camera Account** — those are the
  credentials that go in the RTSP URL, and the camera won't accept RTSP (or
  reliably show up in the scan) until you do.
- **Location** — ZIP code. Used to fetch outdoor temperature for each
  detection (Open-Meteo, no API key needed).
- **Email notifications** — optional. SMTP server + credentials. Gmail
  works with an app-specific password.
- **ntfy push** — optional. Free, account-less push notifications to
  your phone. Pick a hard-to-guess topic name.
- **License activation** — optional. Skip for now; a 30-day trial starts
  automatically. Activate later under **Settings → License**.
- **Done.**

When you finish, you land on the main dashboard. The Engine status card
should show monitoring `Running`, camera `Connected`, and within a few
minutes your first detection (assuming there are birds at the feeder).

### Already running BirdWatchAI somewhere else?

If this Pi is replacing an existing install — a Windows or macOS box running
BirdWatchAI Server, or the old WinForms desktop app — you don't have to retype
its settings. Go to **Settings → Config → Import a configuration** and pick that
install's `config.json`. Both formats are recognised automatically.

On a Windows or macOS server the file is in the `data` folder next to its
`docker-compose.yml` — e.g. `C:\Users\you\BirdWatch\data\config.json`. The
compose file bind-mounts that folder, so it's an ordinary folder you can browse
to. Copy it to whatever machine your browser is on (USB stick, network share,
`scp`) and pick it in the file dialog.

Nothing is applied when you pick the file. You get a table of every setting that
would change, current value beside proposed, with a checkbox per row — untick
anything you want to keep — and a **"Before Migration"** backup is taken before
the first change lands, so it's reversible from **Settings → Config → Backups**.

Two things worth knowing:

- **Your log folder is never imported.** It's a path on the machine that wrote
  the file, and a `C:\…` path means nothing inside the Pi's container.
- **Check the license and community rows if the old server is still running.**
  The community feeder identity is derived from the license key, so importing it
  makes both installs post to the community as the same feeder. That's what you
  want when you're *moving* a feeder and retiring the old machine. If both will
  run at once, untick those rows so the Pi keeps a separate identity.

Detection history is separate — see **Settings → Config → Import detection
history**, which copies the old database and its snapshots in from
`data/migration/`.

## What just happened

- Your detection history + config live at `~/birdwatch/data/` on the Pi.
  Back this folder up if you care about the data — losing it means
  losing every detection and your settings.
- The container has `restart: unless-stopped`, so it auto-starts on boot
  and recovers from crashes. No need to start it manually after a reboot.
- The dashboard polls
  [this repo's releases](https://github.com/JoeBarraco/birdwatchai-server-releases/releases)
  every 30 minutes. When a newer release publishes, the **⬆ Update
  available** button appears on the Engine status card — click it for
  the changelog, then update with `docker compose pull && docker compose up -d`
  in `~/birdwatch/`.

## If something didn't work

| Symptom | What to try |
|---|---|
| `ssh: Could not resolve hostname` | Use the Pi's IP instead of `.local` — find it in your router's admin page. (BirdWatchFinder can't help yet at this step; it looks for the running server on port 8080, which doesn't exist until after install.) |
| Dashboard `birdwatchai.local:8080` won't load / don't know the Pi's IP | Run **BirdWatchFinder** (see [FIND-SERVER.md](FIND-SERVER.md)) — it scans your LAN and hands you a clickable link to the dashboard. |
| Don't know the camera's IP for the RTSP URL | **BirdWatchFinder** (see [FIND-SERVER.md](FIND-SERVER.md)) also finds Tapo / ONVIF cameras and prints their IPs. Enable the camera's "Camera Account" in the Tapo app first. |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` / `Host key verification failed` | Expected after re-imaging the SD card, swapping Pis, or reusing a hostname — the Pi made new host keys and your PC remembers the old ones. Run `ssh-keygen -R birdwatchai.local` (and again with the IP if you've connected that way too), then reconnect and accept the new fingerprint. See [Step 3](#if-ssh-shouts-remote-host-identification-has-changed) for how to verify the fingerprint first. |
| `nmtui` → **Activate a connection** shows no Wi-Fi networks | The radio is off. In nmtui: **Radio** → **Turn Wi-Fi on** (or `nmcli radio wifi on`), then try **Activate a connection** again. Still empty? Set the country code: `sudo raspi-config nonint do_wifi_country US`. See [Step 3](#if-wi-fi-didnt-come-up-on-first-boot). |
| `Permission denied (publickey,password)` | Username typo, or you didn't enable password SSH in Step 1's Services tab. Re-image. |
| `docker: command not found` after Step 5 | The Docker install script failed silently. Run again and watch for errors. |
| `denied: requires authentication` on `docker compose up` | The GHCR package isn't public yet. Tell Joe. |
| Dashboard returns "site can't be reached" | `docker ps` — is the container running? If not, `docker logs birdwatch` shows why. |
| Camera shows "disconnected" in the dashboard | Wrong RTSP URL, wrong credentials, or the camera blocks the connection. Try the URL in VLC first to confirm. |
| Detection timestamps off by several hours | The host's timezone is wrong (defaulted to `Etc/UTC`). Fix: `sudo timedatectl set-timezone America/New_York` (substitute your zone — list them with `timedatectl list-timezones \| grep America`), then `cd ~/birdwatch && docker compose restart birdwatch`. `docker exec birdwatch date` should now match your wall clock. |
| "Watchtower unreachable" when you click **Apply update** | Usually not Watchtower — check it's actually down before assuming (`docker ps` should show `birdwatch-watchtower` as `Up (healthy)`). If it's healthy, the two containers can't see each other. Most often that's because `birdwatch` runs with `network_mode: host`, which gives it no Docker DNS, so the `watchtower` service name doesn't resolve. Confirm with `docker exec birdwatch getent hosts watchtower` — no output means DNS is the problem. Fix: make sure the `watchtower` service in your `docker-compose.yml` has `ports: - "127.0.0.1:8081:8080"`, then `docker compose up -d`. Verify with `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/v1/update` — **`401` is success** (reachable, asking for its token); `000` means still unreachable. |

For anything else, open an issue on this repo with the output of
`docker logs --tail 200 birdwatch` and a brief description of what you
tried.
