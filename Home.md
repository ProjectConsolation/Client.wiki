# Project: Consolation

<p align="center">
  <img src="assets/consolation.png" alt="Project: Consolation" />
</p>

Project: Consolation is an experimental enhancement project for the PC version of *007: Quantum of Solace* multiplayer.

Its goal is to improve, extend, and modernize the stock PC experience while keeping the original game intact at its core. This includes engine patches, gameplay fixes, unlocked and adjusted dvars, custom scripting support, console work, UI improvements, and quality-of-life features for both players and modders.

## Quick Links

- [How do I obtain and install the game?](How-To-Obtain-And-Install)
- [Controller support](Controller-Support)
- [Crash debugging](Crash-Debugging)

## Important

This project is still experimental.

Some features are unfinished, unstable, or actively being reworked. Nightly builds and in-progress features should be treated as testing material, not polished releases.

## Security

Core RCE and packet-parsing risks in the QoS multiplayer path are being actively reviewed and patched.

This includes hardening around compressed server messages, directive expansion, and party member-join handling. The goal is to reduce exposure to remote crashes and exploit-style traffic while keeping normal gameplay behavior intact.

If you are testing a nightly build, please treat network-facing features as in-progress until the security pass is fully validated.

## What It Adds

- Engine and gameplay patches
- Unlocked and adjusted dvars
- Custom GSC script loading and overrides
- Borderless fullscreen and other quality-of-life fixes
- A custom external console and in-game console
- Modding-oriented infrastructure for future expansion

## Sections

### [[Extended Features]]

Includes:

- [[Bots]]
- [[Controller Support]]
- [[Crash Debugging]]
- [[Console]]
- [[Commands]]
- [[Patched Dvars]]
- [[Patched Raw Input]]
- [[Profile Config Tools]]
- [[Ultrawide Support]]

### GSC

- [[GSC Loading And Overrides]]

## Getting Started

For setup, installation, patching, keys, and launcher usage:

- [How To Obtain And Install](How-To-Obtain-And-Install)
