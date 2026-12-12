# Getting started

[Documentation index](index.md)

## Requirements

- macOS 26 or later
- Apple silicon for Homebrew installs
- Swift 6.4 or later when building from source
- Accessibility permission for the `stags` executable
- A logged-in desktop session with ordinary application windows

`stags` uses Accessibility to move windows and private macOS APIs to match window IDs with the active Space. Those APIs and some applications' window behaviour can change across macOS releases.

## Installation

### Homebrew

Install the latest release with [Homebrew](https://brew.sh):

```sh
brew tap starkwm/formulae
brew install starkwm/formulae/stags
```

Start the daemon now and at login after granting Accessibility permission:

```sh
brew services start stags
```

### Build from source

```sh
git clone https://github.com/starkwm/stags.git
cd stags
make build
.build/debug/stags daemon
```

The daemon runs in the foreground. A source build is not installed as a background service automatically.

## Grant Accessibility permission

`stags` needs Accessibility permission to move windows.

On macOS 27.3 and later, macOS no longer prompts for this permission, and the Accessibility list only shows apps with an Accessibility designation. Add `stags` manually:

1. Open System Settings > Privacy & Security > System & App Protection Override.
2. Click **+**, press Command-Shift-G, and enter the resolved path of the `stags` binary. For a Homebrew install, use `realpath "$(which stags)"` to find the versioned path in the Cellar.
3. Start or restart `stags`, for example with `brew services restart stags`.

On earlier macOS versions, grant the permission when prompted, or add `stags` in System Settings > Privacy & Security > Accessibility.

macOS ties the permission to the exact binary. After `brew upgrade stags` or a source rebuild, remove the old `stags` entry and add the new binary.

## Try a tag view

The default control socket is `~/.config/stags/control.sock`. With the daemon running, run commands from a terminal:

```sh
stags query
stags window set work chat
stags view work
stags view work chat
stags stop
```

The daemon starts with tag `1`. `window set work chat` assigns both tags to the focused window. `view work` then shows that window and parks windows still on `1`. `view work chat` shows windows on either tag. For a source build, use `.build/debug/stags` instead of `stags`. Run `stags help` for the full syntax or read the [command line reference](cli.md).

Before trying this with windows you care about, read [window recovery](recovery.md). `stags` records a window's original position before parking it, but some applications reject moves or keep part of the window visible.

## Use it with swm

If `swm` manages the same windows, choose its floating layout. Automatic tiling can move a parked window back on screen. There is no layout coordination between the two daemons yet.
