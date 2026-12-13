# DIY setup

How to build the player yourself on a Raspberry Pi 3 Model B+ instead of using the ready-made image. Every command below runs **on the Pi**, over SSH or on a keyboard and screen attached to it.

Written for **Raspberry Pi OS Lite (Legacy) Bullseye**, the last release with the composite output this project relies on. Newer releases use the KMS display driver, which this setup does not support.

## What's in this folder

| File | Goes to | What it does |
|---|---|---|
| `video-player.sh` | `/usr/local/bin/video-player.sh` | Plays every `.mp4` in `/home/mediaplayer/media` in a loop, full screen on the composite output |
| `keyboard-control.sh` | `/usr/local/bin/keyboard-control.sh` | Turns USB keyboard or numpad presses into player commands |
| `mplayerctl.conf` | `/etc/tmpfiles.d/mplayerctl.conf` | Creates the control pipe `/run/mplayerctl/control` at every boot |
| `video-player.service` | `/etc/systemd/system/video-player.service` | Starts the player at boot and restarts it if it stops |
| `numpad-control.service` | `/etc/systemd/system/numpad-control.service` | Starts the keyboard control at boot |

## 1. Install the packages

```bash
sudo apt update
sudo apt install -y mplayer evtest
```

`mplayer` plays the video; `evtest` reads the keyboard.

## 2. Create the player user and the media folder

```bash
sudo useradd -m -G video,audio mediaplayer
sudo passwd mediaplayer
sudo -u mediaplayer mkdir -p /home/mediaplayer/media
```

The `video` group lets the player draw to the screen (`/dev/fb0`); the `audio` group lets it use the sound output.

## 3. Force composite output in `config.txt`

Open the boot configuration:

```bash
sudo nano /boot/config.txt
```

Add these lines at the end (or change them if they're already there):

```ini
# Composite video out, even when an HDMI screen is plugged in
hdmi_ignore_hotplug=1
# 0 = NTSC (North America, Japan); 2 = PAL (Europe, Australia)
sdtv_mode=0
# 1 = 4:3 picture
sdtv_aspect=1
# Analogue audio on the 3.5 mm jack
dtparam=audio=on
```

Then make sure the KMS driver is **off**: if there's a line `dtoverlay=vc4-kms-v3d`, put a `#` in front of it.

## 4. Copy the files into place

From this folder:

```bash
sudo install -m 755 video-player.sh keyboard-control.sh /usr/local/bin/
sudo install -m 644 mplayerctl.conf /etc/tmpfiles.d/
sudo install -m 644 video-player.service numpad-control.service /etc/systemd/system/
```

## 5. Turn the services on

```bash
sudo systemd-tmpfiles --create /etc/tmpfiles.d/mplayerctl.conf
sudo systemctl daemon-reload
sudo systemctl enable video-player.service numpad-control.service
```

Check the control pipe exists:

```bash
ls -l /run/mplayerctl/control
```

Expected: a line starting with `prw-rw----` and `mediaplayer mediaplayer`. The `p` means it's a pipe.

## 6. Add a video and reboot

Encode your video with the command in [`../crt_convert.md`](../crt_convert.md), copy it into `/home/mediaplayer/media`, then:

```bash
sudo reboot
```

The video should start on the composite output within a few seconds of boot.

## If it doesn't play

```bash
systemctl status video-player.service
journalctl -u numpad-control.service -b
```

- **No video, service keeps restarting:** the media folder has no `.mp4` files; the player waits 5 seconds and tries again.
- **Keys do nothing:** check the pipe exists (step 5); the keyboard service waits until it does.
- **Black screen, audio plays:** check step 3, especially that `vc4-kms-v3d` is off.
