# kiln

Build, test, bundle, sign and package Mac software from the terminal, without Xcode.
One Bash script, about 52 KB. Made for AI agents first, and just as usable by hand. No accounts, telemetry or services.

## Start

```sh
bash ~/Downloads/kiln install     # puts it in ~/.local/bin and tells you if PATH needs a line
kiln setup                        # only if Apple's Command Line Tools are missing
kiln selftest                     # builds real sample projects on your Mac
```

Then:

```sh
kiln new Demo && cd Demo
kiln watch                        # rebuilds and relaunches each time you save
kiln pack dmg --universal
```

`kiln help` lists every command.

## For agents

```sh
kiln skill install             # for you: Claude Code, Codex and Gemini
kiln skill install --project   # for one project, to commit with it
kiln skill                     # print the guide, for any other agent
```

This writes a skill, plus a Claude Code subagent named `kiln-builder` set to `model: haiku` and `effort: low`.
Projects from `kiln new` also get an `AGENTS.md`.

Agents put `--agent` before any command. The log goes to a file and stdout is a short, fixed report:

```
result=fail
command=check
exit=4
message=build failed
issue=Sources/Demo/App.swift:14:16: cannot convert value of type 'String' to specified type 'Int'
log=/path/to/full.log
do=Fix the issue lines, then run next.
next=kiln --agent check
```

It never waits for input and always ends. Each kind of failure has its own exit code, and `next=` is the
exact command to run. `kiln --agent check` builds, signs and tests in one step.

`KILN_TIMEOUT` sets the time limit in seconds (540). `KILN_RUN_SECONDS` sets how long `run` keeps an app open (5).

## What it needs

- Apple's Command Line Tools, version 16 or later. This is the one large piece, and `kiln doctor` shows its size.
- A Swift package (`Package.swift`). For one you already have, run `kiln init`. It does not read `.xcodeproj` files.

## Settings: `kiln.conf`

Plain `KEY=VALUE` lines. The file is parsed, never executed.

| Key | Meaning |
|---|---|
| `NAME` | Executable product name in `Package.swift` |
| `KIND` | `app`, `cli` or `lib` |
| `BUNDLE_ID`, `VERSION`, `BUILD`, `MIN_MACOS` | Written to Info.plist |
| `ICON` | A square PNG (1024x1024 is best) or an `.icns` |
| `RESOURCES` | Folder copied into the app |
| `INFO_PLIST`, `ENTITLEMENTS` | Optional files |
| `SIGN_ID` | `-` for this Mac only, or a certificate name from `kiln identities` |
| `MENU_BAR_ONLY` | `yes` hides the Dock icon |

## The macOS 27 SDK trap

In that SDK, SwiftUI's `@State` is a macro, and its compiler plugin ships only with Xcode.
If your code uses `@State`, kiln looks for an installed SDK that still compiles it and uses that one.
If none does, move the state into an `@Observable` class. New projects from `kiln new` already work that way.

## What still needs Xcode

Run `kiln help xcode` for the substitutes. There is none for the iOS SDK, simulators, Instruments,
or App Store uploads. If you need those, keep Xcode on an external drive formatted as APFS:

```sh
kiln graft /Volumes/DRIVE/Xcode.app
kiln x actool --version
kiln --xcode build
```

Xcode still writes caches to your home folder when its tools run. `kiln space` shows them.

## When something uses the network

kiln never makes a request itself. These steps cause one:

- `kiln setup` with no file: macOS downloads the Command Line Tools. Offline: `kiln setup FILE.dmg`.
- A package with remote dependencies: SwiftPM fetches them on the first build.
- `KILN_TIMESTAMP=yes`: asks Apple for a signing timestamp. Off by default.

Giving an app to other people without a Gatekeeper warning needs a paid Developer ID and Apple's
notarization service. That is an upload to Apple, so kiln leaves it out.
