# Contributing to Daisy the Mew

Thanks for wanting to help! Daisy is a small desktop pet built with [Ebiten](https://ebitengine.org/) and Go. Bug fixes, new behaviors, sprite work, and docs improvements are all welcome.

Please keep pull requests focused: one feature or fix per PR.

## Setup

You need:

- **Go 1.26.4 or newer** (see `go.mod`)
- **Git**
- The platform tooling Ebiten requires. See the [Ebiten install guide](https://ebitengine.org/en/documents/install.html) for your OS.

```bash
git clone https://github.com/TanvirTian/daisy-the-mew.git
cd daisy-the-mew
go mod tidy
go run .
```

If `config.toml` is missing, it is created from the defaults on first run.

Useful commands:

```bash
gofmt -w .        # format
go vet ./...      # static checks
go build ./...    # compile without running
```

## Project layout

Code is split by responsibility (`input.go`, `physics.go`, `animation.go`, and so on). Config defaults live in `loader.go` and `config.toml`, and sprites are in `assets/<action>/`.

Daisy renders into a fixed 243x233 transparent window that moves around the screen, so most movement is just `windowPos` updates.

## Adding a new action

Using a hypothetical `ActionTypeEat`:

1. Declare `ActionTypeEat` in `model.go`.
2. Add a sprite source field to `GameConfig` and `Game`, and load it in `NewGame`.
3. Add the sprite paths in `main.go`.
4. In `behavior.go`, add a case to `updateCurrentAction`. If it should happen randomly, add it to `chooseNextNaturalAction`.
5. In `animation.go`, handle frame order, movement, and when the action ends (usually back to `ActionTypeIdle`).
6. Add any tunable values to `TuningConfig`, `DefaultTuningConfig`, and `config.toml`.
7. Update the README if the behavior is visible to users.

Single-frame actions need a repeat count (see `idleLoopTarget`) so they don't end immediately.

## Assets

New or improved sprites are welcome. Please match the existing art style.

- Use transparent PNGs with the cat aligned to the bottom of the frame.
- Keep a consistent canvas size within an action so she doesn't jitter.
- Follow the existing naming: `assets/<action>/<prefix><n>.png`. Case matters on Linux.

## Code style

- Run `gofmt` and `go vet ./...` before committing.
- Keep files single-purpose, matching the current split.
- Comment on why, not what.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) in the imperative mood:

```
feat: add free-fall bounce physics
fix: keep Daisy on screen after a long drag
docs: update feature section
```

## Pull requests

There is no automated test suite yet, so please test manually and say what you checked in the PR. A quick pass:

- [ ] `gofmt -l .` prints nothing, `go vet ./...` is clean, `go build ./...` works
- [ ] Daisy launches and is transparent, undecorated, and always on top
- [ ] Walking, running, idle, and sleep still work
- [ ] Pick up, drag, drop, and bounce still work
- [ ] `Esc` and double right-click still quit
- [ ] Works with the default `config.toml` and after deleting it

For visual changes, attach a short recording or GIF. Branch from `main` (for example `feat/cursor-follow`).

By contributing, you agree that your work is licensed under the project's [MIT License](LICENSE).

## Reporting bugs

Open an issue and include:

- Your OS and desktop environment (transparency and always-on-top vary by platform)
- Your Go version (`go version`)
- Steps to reproduce
- Any console output, such as `[Audio Error]` or `[Config]` messages
- A screenshot or recording if the bug is visual
