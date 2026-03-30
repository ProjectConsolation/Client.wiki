# Command Utilities

Project: Consolation includes a few utility commands that are useful for advanced users, modders, and troubleshooting.

This page only covers commands that are reasonably safe to expose publicly.

## `listassetpool`

Lists assets from a specific asset pool.

Usage:

`listassetpool <poolnumber> [filter]`

Examples:

- `listassetpool 0`
- `listassetpool 13 weapon`

What it does:

- prints the asset names from the selected pool
- optionally filters the results using the extra text argument
- can also show the available asset pool numbers when used without arguments

This is mainly useful for inspecting what assets are loaded and for modding-oriented exploration.

## `commandDump`

Dumps registered command names to the console and can also write them to a file.

Usage:

`commandDump [filename]`

Example:

`commandDump commands`

If you provide a filename, the dump is written under the `consolation` folder and `.txt` is added automatically if needed.

## Important Note

`commandDump` is not finished yet and can produce mangled or unreliable results.

Treat it as a rough helper for inspection, not as a fully trustworthy source of command information.
