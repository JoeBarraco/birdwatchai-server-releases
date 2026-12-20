# Raspberry Pi setup with the BirdWatchAI image

The quick way to set up a Raspberry Pi: flash the BirdWatchAI image, boot, and open the
dashboard. No command line, no Docker install, no cable: Wi-Fi is set up from your phone.
About 15 minutes, most of it waiting.

If you'd rather install BirdWatchAI on a Pi you already use, follow
[PISETUP.md](PISETUP.md) instead.

## What you need

- **A Raspberry Pi 4 or Pi 5**, 2 GB or more. A Pi 3 works, more slowly.
- **A microSD card, 16 GB or larger.** 32 GB class A2 is best (e.g. SanDisk Extreme, Samsung
  Pro Endurance): cheap cards wear out under the detection database.
- **The official power supply** for your Pi.
- **A phone**, and your home Wi-Fi password. (Or an Ethernet cable to your router.)
- **[Raspberry Pi Imager](https://www.raspberrypi.com/software/)** on a PC or Mac, and an SD card
  reader.

## 1. Download the image

From the [latest release](https://github.com/JoeBarraco/birdwatchai-server-releases/releases/latest),
download **BirdWatchAI-Pi-&lt;version&gt;.img.xz** (about 1 GB). No need to unzip it.

## 2. Flash the card

1. Open **Raspberry Pi Imager** and put the SD card in the reader.
2. **Choose Device**: your Pi model.
3. **Choose OS**: scroll to the bottom, **Use custom**, and pick the `.img.xz` you downloaded.
4. **Choose Storage**: the SD card. Imager erases it, so check it's the card.
5. If Imager offers **OS customisation**, you can skip it. **Leave Wi-Fi blank**: you'll set it up
   from your phone in step 4. Setting a username and password is only for logging in to the Pi's
   command line; the dashboard doesn't need it.
6. Write, and wait for Imager to finish and verify.

## 3. Boot

Put the card in the Pi and plug in power. The first boot takes a few minutes (longer on a Pi 3).

Using an Ethernet cable? Plug it in before power, skip step 4, and go to step 5.

## 4. Connect it to your Wi-Fi from your phone

When the Pi finds no network, its green light **blinks slowly** (after 1–3 minutes) and it opens a
Wi-Fi network of its own called **BirdWatchAI-Setup-XXXX**.

1. On your phone, open Wi-Fi settings and join **BirdWatchAI-Setup-XXXX**.
2. A setup page opens by itself. (If it doesn't, open `http://10.42.0.1` in your browser.)
3. Pick your home Wi-Fi, type its password, and tap **Connect**. Your phone drops off the setup
   network; that's expected.
4. Watch the light: it **blinks fast** while the Pi joins, then goes **steady**.

If the light goes back to a **slow blink**, it didn't work. Rejoin BirdWatchAI-Setup-XXXX and the
page tells you why: usually a mistyped password, a 5 GHz-only network (a Pi 3 sees only 2.4 GHz),
WPA3-only security, or a guest network with a sign-in page.

| Light | Means |
| --- | --- |
| Blinking slowly | Setup mode: join BirdWatchAI-Setup-XXXX from your phone |
| Blinking fast | Joining your Wi-Fi |
| Steady | Online |

## 5. Open the dashboard

Put your phone (or computer) back on your home Wi-Fi and go to
**[birdwatchai.com/setup](https://www.birdwatchai.com/setup)**. Tap **Open my feeder**.

The setup wizard opens: it finds your camera, checks the picture, and asks what to detect and
share. The first time, the dashboard can take a few more minutes to start (up to 15 on a Pi 3).

**No "Open my feeder" button?** Make sure the phone is on the same Wi-Fi as the Pi, not mobile
data, and tap **Look again**. Or open `http://birdwatchai.local:8080`. If that doesn't work
either, find the Pi in your router's device list (it shows as `birdwatchai`) and open
`http://<that address>:8080`, or use [BirdWatchFinder](FIND-SERVER.md).

## Changed Wi-Fi later?

New router or new password: the Pi notices it can't connect and goes back to setup mode by itself
after a few minutes (slow blink). Repeat step 4. After a power cut it waits for your router to come
back and rejoins on its own.

## Updates

The dashboard shows **⬆ Update available** when a new release is out. Click it, then **Apply
update**. You don't need a new image for updates.
