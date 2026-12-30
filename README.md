# OpenSky
<img width="2172" height="724" alt="OpenSky open-window calendar logo" src="https://github.com/user-attachments/assets/02481f6e-e7b1-4418-8ce7-6a9d387bf25a" />

This is a fork of [OpenSky by CosmoJM](https://github.com/CosmoJM/OpenSky), a family wall calendar and home dashboard for a Raspberry Pi touchscreen. This page lists only what has been added in this fork; see the original project for everything else.

## Added in this fork

**Remote access and backups**
- **Settings from a computer:** set a password under phone setup → Sign-in and access, then open the setup address from a Mac or PC on your home network. See [configure](docs/configure.md).
- **Dropbox backups:** the nightly backup can go to your own Dropbox, and you can restore from it. See [Dropbox backup](docs/dropbox-backup.md).

**Photos and cameras**
- **Photos from Dropbox:** the slideshow can show the photos in your Dropbox app folder. See [Photos from Dropbox](docs/configure.md#photos-from-dropbox).
- **Cameras:** live view of a doorbell or other RTSP camera as its own page, live only while it's open. See [Cameras](docs/configure.md#cameras-doorbell-unifi-protect).
- **Doorbell ring:** a ring brings the camera up on the screen. See [When the doorbell rings](docs/configure.md#when-the-doorbell-rings).
- **Doorbell chime:** a ring plays a "ding-dong" through the Pi's speaker. See [When the doorbell rings](docs/configure.md#when-the-doorbell-rings).

**Home and lists**
- **Sports pill:** always shows your team's next game, and keeps it beside the score on game day. See [Header](docs/configure.md#header-top-bar).
- **Due dates on lists:** an optional due date on list items. See [Lists](docs/configure.md#lists).
- **Browser page:** a page for any secure website, with bookmarks, an optional PIN and an ad-blocking switch. See [Browser page](docs/configure.md#browser-page-any-website-with-bookmarks).

**Screen**
- **Turn off when not used:** the screen turns off after a set time without a touch. See [Settings panel](docs/configure.md#the-settings-panel-on-the-screen).

## Install
On a Raspberry Pi 4/5 with Raspberry Pi OS (64-bit, desktop) and a touchscreen:
```bash
git clone https://github.com/jbshep1998/OpenSky_JBS.git ~/OpenSky && cd ~/OpenSky && ./install.sh
```
Step by step: [Install](docs/install.md) · settings: [Settings](docs/configure.md) ·
Google Calendar with editing: [Google Calendar](docs/google-calendar.md) ·
Outlook with editing (advanced): [Outlook Calendar](docs/outlook-calendar.md) ·
help: [Troubleshooting](docs/troubleshooting.md)

## Docs
- **For people:** [`docs/`](docs/README.md).
- **Changes:** [CHANGELOG.md](CHANGELOG.md).
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md).
- **For AI assistants:** start with [`AGENTS.md`](AGENTS.md).
