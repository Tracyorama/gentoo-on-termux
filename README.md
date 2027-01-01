# Gentoo on Termux

This is my guide to running Gentoo Linux inside Termux on an Android phone.
It uses proot-distro. You do not need root.
proot-distro 5 installs Gentoo from a Docker image.
I tested these steps on a Nokia XR20, on Android, arm64, on 2026-12-25.
The steps below are the exact ones I ran, and they worked.

![Gentoo on Termux with TracyMux prompt and GitHub stats](docs/gentoo.jpg)

My Gentoo login: the Gentoo logo, my prompt and my GitHub stats.

## Prerequisites

1. Install Termux. Get it from F-Droid (https://f-droid.org/packages/com.termux/) or from GitHub (https://github.com/termux/termux-app).
   Do not install Termux from the Google Play Store. That copy is old and does not work well.
2. Do not mix F-Droid and GitHub updates. If you install from one, keep updating from that one.
3. Install proot-distro:
```
pkg install proot-distro
```
These steps use proot-distro 5. Check your version with `proot-distro --version`.

## Install Gentoo

Run this command in Termux:
```
proot-distro install --name gentoo gentoo/stage3:latest
```
This image is official. It has builds for arm64 and for other chips.
If your phone has a different chip and the image fails for your device, search Docker Hub for a Gentoo stage3 image for your chip. Then use that image name in the same command.

## Make a short alias

1. Add this line to your Termux `~/.bashrc`:
```
alias plg='proot-distro login gentoo'
```
2. Load the change:
```
source ~/.bashrc
```
3. Type `plg` to enter Gentoo.
   It logs you in as root. You will see a prompt like `localhost ~ #`.

## Update the package list

Run this inside Gentoo, one time:
```
emerge --sync
```
This is Gentoo's version of a package update. You only need to do it at the start, and now and then later.
To upgrade installed packages later, run:
```
emerge --ask --getbinpkg -u @world
```
This is slow on a phone.

## Fix the sandbox errors

On my phone, emerge failed with sandbox errors until I added these two lines to `/etc/portage/make.conf`:
```
FEATURES="-network-sandbox -ipc-sandbox -pid-sandbox"
MAKEOPTS="-j1"
```
The first line turns off the build sandbox. The sandbox does not work inside proot.
The second line uses one job, so the phone does not run out of memory.

## Install packages with prebuilt binaries

Compiling from source on a phone is slow. It can also crash with "Signal 9", when Android runs out of memory.
Add `--getbinpkg` to download a ready-made package instead. Then nothing compiles on the phone.
Here is an example with fastfetch:
```
emerge --ask --getbinpkg fastfetch
```
The same command works for other packages. For example:
```
emerge --ask --getbinpkg neofetch
emerge --ask --getbinpkg net-libs/nodejs
```
The package may still print kernel warnings about missing kernel sources. On a phone these are harmless.
Run `neofetch` to test it.

Tip: some packages still have to compile, and a long build can lose the connection. Start a tmux session first with `tmux new -s yourname`, then run `emerge` inside it. Press Ctrl-b, then d to leave it running. `tmux ls` shows the session is still there, and `tmux attach -t yourname` takes you back. If Android kills Termux fully, the session can still end.

## Signal 9 (out of memory)

Android can stop an app that uses too much memory. When that happens, Termux closes and you see "Signal 9".

These steps fixed it for me:
1. Stop the phone from sleeping while a build runs:
```
termux-wake-lock
```
2. Keep Termux open on the screen until the command ends.
3. In phone Settings, Apps, Termux, Battery, pick Unrestricted.
4. In Developer options, turn on "Disable child process restrictions". Leave "Background process limit" at Standard limit.

When you are done, run `termux-wake-unlock`.

## My prompt (optional)

This is my TracyMux prompt. It has a Parrot style look.
Paste this into Gentoo:
```
cat >> ~/.bashrc << 'EOF'
PS1='\[\e[92m\]┌──(\[\e[33m\]Tracy\[\e[37m\]💀️\[\e[33m\]Mux\[\e[92m\])-[\[\e[37m\]\w\[\e[92m\]]\n└─≽\[\e[0m\] '
EOF
source ~/.bashrc
```
The skull is plain text. Termux draws it, so it works inside Gentoo without anything extra.
You can make it your own. Replace Tracy and Mux with your own name, for example your first name, or a name you like. You can also change the colors.

A new Gentoo login reads `~/.bash_profile`, so it skips `~/.bashrc`. To get your prompt and neofetch at every login, run these two lines once inside Gentoo:
```
echo 'source ~/.bashrc' >> ~/.bash_profile
echo 'neofetch' >> ~/.bashrc
```
Then type `exit` and log in again with `plg`.

## GitHub stats card with gh-ascii (optional)

These are the same steps as in my other guide, https://github.com/Tracyorama/Tracyorama (termux/GH-ASCII-HOWTO.md), done in Gentoo.
1. Install Node.js:
```
emerge --ask --getbinpkg net-libs/nodejs
```
2. Load the new path:
```
source /etc/profile
```
3. Install the package:
```
npm install -g @sachinthapa572/gh-ascii --force --ignore-scripts
```
4. Run it:
```
npx --yes @sachinthapa572/gh-ascii Tracyorama --no-cutout
```
5. Make it short. Add this alias to Gentoo `~/.bashrc`:
```
echo "alias gh-ascii='npx --yes @sachinthapa572/gh-ascii'" >> ~/.bashrc
source ~/.bashrc
```
6. Then type this to see the card:
```
gh-ascii Tracyorama --no-cutout
```
Replace Tracyorama with your own GitHub name.

The package uses onnxruntime, which has no build for Android. That is why `--ignore-scripts` and `--force` are needed. `--no-cutout` keeps the full avatar.
Credit: gh-ascii by sachinthapa572, MIT licence, https://www.npmjs.com/package/@sachinthapa572/gh-ascii

## More customization (optional)

For the keyboard, wallpaper, banners and Termux welcome screen, see my other repo:
https://github.com/Tracyorama/termux-keyboard-and-display

Those steps run in Termux. Inside Gentoo, the tools that do the same jobs are fastfetch or hyfetch for the system info and the display logo, and gh-ascii for the GitHub stats card. They are set up in the sections above.

## Pentoo overlay (optional)

The Pentoo overlay adds security-testing tools to Gentoo.

These commands worked on my Nokia XR20 in Termux:
```
emerge --ask --getbinpkg eselect-repository dev-vcs/git
eselect repository enable pentoo
emaint sync -r pentoo
```

If the sync fails to reach GitHub, add this line to `/etc/hosts`:
```
140.82.114.4 github.com
```
Then sync again with `emaint sync -r pentoo`.

Warning: Pentoo is built for amd64/x86 only. On an arm64 phone, meta-packages such as `pentoo/pentoo` and big suites like Metasploit will not install. Install small single tools instead, one at a time. Run `emerge --search pentoo` to find them.

## System maintenance

Keep your package list and search index fresh with a few commands:

- `emaint --sync` updates your package list. Run it at most once a day.
- `eix-update` rebuilds the eix search index. Run it after a sync. This only works if you installed eix first.
- `emerge --sync` does the same job as `emaint --sync`. Use one or the other.

Gentoo asks users not to sync more than once a day. Too many syncs can get you temporarily blocked from the servers.

Be patient. A sync and compiling packages can take a while, especially on a phone.

## Notes and credits

- Tested by Tracy Wells: https://github.com/Tracyorama and https://tracyorama.github.io
- Built with Buffy, who lives at [Freebuff](https://freebuff.com/?ref=ref-1340a096-294b-403e-978a-1e81b0ed0ea7&via=rewards_link)
- proot-distro is by the Termux team. It is under the GPL-3.0 licence.
- Gentoo is its own project.
- gh-ascii is by sachinthapa572, MIT licence, https://www.npmjs.com/package/@sachinthapa572/gh-ascii

For more customization options, see my other repos: https://github.com/Tracyorama?tab=repositories
