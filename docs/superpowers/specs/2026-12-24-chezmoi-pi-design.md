# Pi upgrades through chezmoi

## What changes

`chezmoi update` pulls pinned Pi versions from the dotfiles, applies user-level Pi configuration and skills, and installs the selected Pi and extensions after the files are in place. A clean machine uses the same flow with `chezmoi apply`. The starting Pi version is `1.11.0`. Version bumps are reviewed dotfile changes, not checks for the latest releases on every run.

Track the current npm extension versions and Git checkouts, plus the npm release of the previously configured but unresolved Ghostty extension. Keep the active settings and Pi Slate preferences. Existing tracked standalone skills stay where they are; public standalone skills not yet tracked are captured with their supporting files and provenance so their versions travel with the dotfiles.

The organisation-only `publishing-horizon-metrics` skill can be sourced from a machine-local checkout without exposing its source or contents in this repository. If that checkout is not configured, leave any existing install in place and report how to opt in. Project settings, credentials, trust decisions, sessions, memories, and caches stay local. Applying the settings must not reset Pi's changelog history.

## Approaches

- Use chezmoi as the entry point and mise as the only binary installer. A dedicated mise tool entry gives Pi a version of its own and reuses the existing Node 24 setup. Chezmoi applies settings and invokes Pi's package installer for the pinned extensions. This is the chosen approach.
- Use an official standalone Pi install script from chezmoi. This can work, but it adds a separate update mechanism and a second binary until the existing Node-global install is migrated.
- Check upstream for new releases on every `chezmoi update`. This would advance versions without a dotfile change and would not reproduce the same install on another machine.

## Verification

Test a first apply, a second unchanged apply, and an upgrade in an isolated home. Check the executable chosen when an old Node-global Pi is present, the installed package versions and Git commits, and that user state and existing private skills survive. Check that failed installs are reported and retried on the next apply. Do not run the migration against the live home as a test.
