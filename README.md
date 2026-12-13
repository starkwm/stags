<p align="center">
    <img src="docs/stags-banner.png" alt="stags" width="600">
</p>

# stags

Window tagging for macOS.

`stags` assigns one or more tags to each window in the active macOS Space. Choose which tags to show, and the daemon parks other windows at a display edge. It does not switch native Spaces.

`stags` is an early implementation. Some applications refuse off-screen moves, and [swm](https://github.com/starkwm/swm) automatic tiling can move parked windows back on screen. Use `swm`'s floating layout while the two daemons lack layout coordination.

## Requirements

- macOS 26 or later
- Apple silicon for Homebrew installs
- Swift 6.4 or later when building from source
- Accessibility permission for `stags`

`stags` uses private macOS APIs to match windows with the active Space. A macOS update may change behaviour that it relies on.

## Quick start

```sh
brew tap starkwm/formulae
brew install starkwm/formulae/stags
brew services start stags
```

Grant Accessibility permission before using `stags`. On macOS 27.3 and later, add the executable in System Settings > Privacy & Security > System & App Protection Override, as described in [getting started](docs/getting-started.md#grant-accessibility-permission).

Tag the focused window before changing the view:

```sh
stags window set work
stags view work
stags query
```

Run `stags stop` to restore parked windows and stop the daemon. If a parked window is on another macOS Space, switch to that Space and run `stags restore` before stopping. See [getting started](docs/getting-started.md) for source builds and setup, and [window recovery](docs/recovery.md) for move failures and interrupted sessions.

## Documentation

Read the docs on [stark.software/stags](https://stark.software/stags/) or browse the [documentation index](docs/index.md).

- [Getting started](docs/getting-started.md): requirements, installation, permissions, and source builds.
- [Tags and views](docs/tags-and-views.md): window membership, visible tags, and the active macOS Space.
- [Command line](docs/cli.md): commands, socket selection, and query output.
- [Window recovery](docs/recovery.md): parking records, shutdown, and restoring windows after a failed move.
- [Development](docs/development.md): source layout, build commands, tests, and desktop checks.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
