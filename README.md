# Gentoo on Termux

This is my guide to running Gentoo on Termux on a Nokia XR20 (arm64).
It uses
proot-distro, so no root is needed.
I tested the steps on my own phone.

If you get stuck, open an issue and paste what you saw.
I check issues when I can.

TracyMux - Making the toughest distro simple.

---

## Prerequisites

- A phone with arm64 (aarch64). Most modern Android phones are arm64.
- Termux from F-Droid or GitHub. Do not use the Google Play version.
- Pick updates from F-Droid or GitHub, and do not mix them. If you install from one, keep updating from that one.

## Install proot-distro

Run this in Termux:

```
pkg update
pkg install proot-distro
```

## Install Gentoo

```
proot-distro install gentoo
```

The first download is large, about 380 MB.

## Log in

```
proot-distro login gentoo
```

## Simple prompt

At first, the prompt in Gentoo may look plain, like `root@localhost`.
To use a simple custom prompt, run:

```
cat >> ~/.bashrc << 'EOF'
PS1='gentoo# '
EOF
source ~/.bashrc
```

Or you can set it in the emulator settings.

## Sync packages

```
emerge --sync
```

This can take a while on a phone.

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
