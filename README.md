# CodersFakeroot

A short Termux shell helper that starts Bash through proot's root-like mode.

## What it does

Root.sh installs proot if needed and launches a shell using proot's simulated root identity.

## Requirements

- Termux
- Bash
- proot
- figlet (used for the terminal banner)

## Run

Review Root.sh, then execute it:

~~~bash
bash Root.sh
~~~

## Important clarification

This does not root or unlock the Android device. proot provides a userspace environment that can make some commands appear to run as root inside the emulated environment; it does not grant kernel-level privileges or bypass Android security controls.

## Status

This is a minimal Termux demonstration script, not a root exploit or full Linux distribution.
