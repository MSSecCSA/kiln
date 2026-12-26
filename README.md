<div align="center">

# kiln

**Build, test, sign and package Mac apps without Xcode.**

One Bash script. No dependencies. Made for AI agents, comfortable for people.

![macOS](https://img.shields.io/badge/macOS-Swift_6-F05138?logo=swift&logoColor=white) ![Bash 3.2](https://img.shields.io/badge/Bash-3.2-4EAA25?logo=gnubash&logoColor=white) ![One file, 56 KB](https://img.shields.io/badge/one_file-56_KB-0A7BBB) ![No telemetry](https://img.shields.io/badge/telemetry-none-555555)

[Quick start](#quick-start) · [For agents](#for-agents) · [Commands](#commands) · [Settings](#settings) · [Limits](#what-still-needs-xcode) · [Troubleshooting](#troubleshooting)

</div>

---

kiln turns a Swift package into a signed `.app`, `.dmg`, `.pkg` or command-line tool. It drives the
compilers in Apple's Command Line Tools, so you can skip the full Xcode install.

> [!NOTE]
> **Are you an AI agent?** Run `kiln --agent help` for your full instructions, or read [For agents](#for-agents).
> The short version: after every edit run `kiln --agent check`, then do what `do=` and `next=` say.

## Quick start

**1. Install**

```sh
git clone https://github.com/MSSecCSA/kiln.git
cd kiln
bash kiln install      # copies it to ~/.local/bin, and says so if your PATH needs a line
kiln doctor            # shows what works on this Mac
```

If `doctor` says the Command Line Tools are missing, run `kiln setup` and click through Apple's installer.

**2. Make an app**

```sh
kiln new Demo
cd Demo
kiln watch             # opens the app, and rebuilds it every time you save
```

**3. Ship it**

```sh
kiln pack dmg --universal      # dist/Demo-1.0.0.dmg, for Apple silicon and Intel
```

<details>
<summary><b>I already have a Swift package</b></summary>

<br>

```sh
cd MyPackage
kiln init              # writes kiln.conf; add --cli or --lib if it is not an app
kiln check
```

kiln reads `Package.swift`. It does not read `.xcodeproj` files.

</details>

<details>
<summary><b>I have an Xcode project</b></summary>

<br>

You can keep the `.xcodeproj` and add kiln beside it. The code stays where it is:

1. Write a `Package.swift` whose targets use `path:` to point at your existing folders. Put `.xcassets` and
   `.entitlements` files in `exclude:`.
2. Run `kiln init`, then copy the bundle ID, version and entitlements path into `kiln.conf`.
3. Move any `INFOPLIST_KEY_*` build settings into an `Info.plist`, and set `INFO_PLIST=Info.plist`.
4. Convert XCTest tests to Swift Testing. Xcode 16 and later runs those too.
5. Run `kiln check`.

An agent can do this for you: the steps are in the guide that `kiln skill` prints.

</details>

<details>
<summary><b>Prove it works on this Mac</b></summary>

<br>

```sh
kiln selftest
```

This builds, tests, signs and packages real sample projects in a temporary folder. It takes about five minutes.

</details>

## For agents

Compiler logs are long and noisy. With `--agent`, kiln saves the log to a file and prints a short report
that has the same shape every time, so that a small, low-effort model can follow it.

```mermaid
flowchart LR
    A[Edit code] --> B["kiln --agent check"]
    B --> C{"result?"}
    C -->|ok| D[Done]
    C -->|fail| E["Do what the do line says"]
    E -->|"next is a command"| F["Run that command"]
    F --> C
    E -->|"next is none"| G["Stop and report"]
```

### Teach your agents

```sh
kiln skill install             # for every project of yours
kiln skill install --project   # for this project only, so you can commit it
```

| Installed file | Used by |
|---|---|
| `.claude/skills/kiln/SKILL.md` | Claude Code |
| `.claude/agents/kiln-builder.md` | Claude Code, as a subagent set to `model: haiku` and `effort: low` |
| `.agents/skills/kiln/SKILL.md` | Codex and Gemini CLI |

For any other agent, `kiln skill` prints the guide. Projects made with `kiln new` also get an `AGENTS.md`.

### The report

When it works:

```ini
result=ok
command=check
exit=0
artifact=/work/Demo/dist/Demo.app
log=/path/to/full.log
do=Nothing. It worked.
next=none
```

When it does not:

```ini
result=fail
command=check
exit=4
message=build failed
issue=Sources/Demo/App.swift:14:16: cannot convert value of type 'String' to specified type 'Int'
log=/path/to/full.log
do=Fix the issue lines, then run next.
next=kiln --agent check
```

Keys always come in this order:

| Key | When | Meaning |
|---|---|---|
| `result` | always | `ok` or `fail` |
| `command` | always | The command that ran |
| `exit` | always | The exit code, listed below |
| `message` | on failure | What went wrong, in one line |
| `ran` | after `run` | How the program ended |
| `artifact` | on success | Full path of a file or folder kiln made. Can repeat |
| `issue` | on failure | One compile error or failed test, usually as `file:line:column: text`. Up to 10 |
| `note` | sometimes | A warning worth reading. Can repeat |
| `output` | some commands | A line the program or tool printed. Up to the last 40 |
| `log` | always | Path of the full log, or `none` |
| `do` | always | What to do now, in plain words |
| `next` | always | The exact command to run after that, or `none` |

### Exit codes

| Code | Meaning | What to do |
|:-:|---|---|
| `0` | Worked | Carry on |
| `1` | Other failure | Read `message` and `log` |
| `2` | Wrong command or arguments | Correct the command |
| `3` | Apple's tools are missing or too old | Stop. A person must fix it |
| `4` | Code does not compile | Fix the `issue` lines |
| `5` | A test failed | Fix the code, not the test |
| `6` | Problem in `kiln.conf`, `Package.swift` or a file they name | Fix what `message` says |
| `7` | The program crashed or returned an error | Read `issue` and `output` |
| `8` | Signing or packaging failed | Check `SIGN_ID` |
| `9` | This command needs a person | Stop, or run `next` |
| `124` | Took too long | Try once more, then stop |

### Good to know

- **It always ends.** Agent mode never waits for input, and stops after 540 seconds. Change that with `KILN_TIMEOUT`.
- **Allow enough time.** A first build can take a minute or more, so give the shell command a 10 minute limit.
- **`run` opens apps briefly.** An app has to stay open for 5 seconds, then kiln closes it. Change that with `KILN_RUN_SECONDS`.
- **Some commands are refused.** `watch`, `debug` and installing Apple's tools need a person, so they return code `9`.
- **It works inside an agent's sandbox,** with three exceptions: Keychain access, `.dmg` files and launching an app that
  has its own sandbox. If one of those may be the cause of a failure, `do=` says to try again outside the sandbox first.
- **Working in another folder?** Put `-C DIR` after `--agent`: `kiln --agent -C Demo check`

## Commands

| | Command | What it does |
|---|---|---|
| **Start** | `setup [FILE]` | Install Apple's Command Line Tools. `FILE` is an offline `.dmg` or `.pkg` |
| | `doctor` | Show what works on this Mac |
| | `selftest` | Build real sample projects to prove it |
| | `install [DIR]` | Copy kiln to `DIR` (default `~/.local/bin`) |
| **Project** | `new NAME` | New SwiftUI app. Add `--cli` or `--lib` for the other kinds |
| | `init [NAME]` | Use kiln on a Swift package you already have |
| **Work** | `check` | Build, sign and test. Run it after any edit |
| | `run [-- ARGS]` | Build and launch |
| | `watch [--test]` | Rebuild and relaunch, or retest, on every save |
| | `test [ARGS]` | Run Swift Testing |
| | `debug [-- ARGS]` | Open in `lldb` |
| | `fmt [--check]` | Format the code, or only check it |
| **Ship** | `build` | Compile. Takes `--release` and `--universal` |
| | `bundle` | Make a signed `.app` in `dist/` |
| | `pack zip\|dmg\|pkg` | Package it. Takes `--universal` |
| | `icon PNG [ICNS]` | Turn a PNG into an `.icns` |
| | `identities` | List the signing certificates on this Mac |
| **Disk** | `space` | Show what developer files take up. Deletes nothing |
| | `clean` | Delete this project's `.build` and `dist` |
| **Agents** | `skill [install]` | Print or install the agent guide |
| **Xcode** | `graft XCODE.app` | Borrow an Xcode that lives on another drive |
| | `x TOOL [ARGS]` | Run one of its tools |

Three options go before any command: `--agent`, `-C DIR` and `--xcode` (use the borrowed Xcode).

## Settings

Each project has a `kiln.conf` with plain `KEY=VALUE` lines and no quotes. kiln reads it as text and never executes it.

```ini
NAME=Demo
KIND=app
BUNDLE_ID=local.kiln.demo
VERSION=1.0.0
BUILD=1
MIN_MACOS=14.0
ICON=icon.png
```

| Key | Meaning | Default |
|---|---|---|
| `NAME` | Executable product name in `Package.swift` | required |
| `KIND` | `app`, `cli` or `lib` | `app` |
| `BUNDLE_ID` | Unique ID, such as `com.example.demo` | required, except for `lib` |
| `VERSION`, `BUILD` | Version people see, and build number | `1.0.0`, `1` |
| `MIN_MACOS` | Oldest macOS version, written to Info.plist | `14.0` |
| `ICON` | A square PNG (1024×1024 is best) or an `.icns` | none |
| `RESOURCES` | Folder copied into the app | `Resources` |
| `INFO_PLIST` | A base Info.plist, for extra keys such as privacy descriptions | none |
| `ENTITLEMENTS` | An entitlements file | none |
| `SIGN_ID` | `-` for this Mac only, or a name from `kiln identities` | `-` |
| `MENU_BAR_ONLY` | `yes` hides the Dock icon | `no` |

## What still needs Xcode

Most of what Apple ships only inside Xcode has a substitute:

| Instead of | Use |
|---|---|
| Asset catalogs (`.xcassets`) | PNG or PDF files in `Resources/`, and `ICON=` |
| Storyboards and xibs | SwiftUI, or AppKit in code |
| XCTest | Swift Testing: `import Testing`, `@Test`, `#expect` |
| SwiftUI previews | `kiln watch` |
| `@State` on the macOS 27 SDK | An `@Observable` class ([why](#state-does-not-compile)) |
| `#Preview`, `@Entry`, `@Model` | Leave them out. Their compiler plugins ship only with Xcode |
| Building `.metal` files | Ship the source and call `MTLDevice.makeLibrary(source:)` |

There is **no substitute** for the iOS SDK, simulators, Instruments or App Store uploads. If you need those,
keep Xcode on an external drive formatted as APFS and borrow it:

```sh
kiln graft /Volumes/DRIVE/Xcode.app
kiln x actool --version
kiln --xcode build
```

Xcode's tools still write caches to your home folder. `kiln space` shows them.

## Troubleshooting

### `@State` does not compile

In the macOS 27 SDK, SwiftUI's `@State` is a macro whose compiler plugin ships only with Xcode. kiln looks for an
older installed SDK that still compiles it. If there is none, move the state into an `@Observable` class, which is
what projects from `kiln new` already do.

### Other people's Macs block the app

By default the app is signed for your Mac only. Sharing it without a Gatekeeper warning needs a paid Apple Developer ID
and Apple's notarization service. Notarizing uploads the app to Apple, so kiln leaves that step out.

### A package's image or file is missing in the finished app

Put files in `Resources/` and load them with `Bundle.main`. `Bundle.module` can miss them inside an `.app`.

### Something else

Run `kiln doctor`. If you use `--agent`, the path after `log=` has the full output.

## Privacy and network

kiln has no accounts and no telemetry, and makes no network requests itself. Three things make Apple's tools go online:

| When | What happens |
|---|---|
| `kiln setup` with no file | macOS downloads the Command Line Tools from Apple |
| Your package has remote dependencies | SwiftPM downloads them on the first build |
| You set `KILN_TIMESTAMP=yes` and sign with a certificate | Signing asks Apple for a timestamp. Off by default |

## Requirements

- A Mac with Apple's Command Line Tools, version 16 or later. `kiln doctor` shows how much space they use.
- Tested on macOS 27.2 on Apple silicon, with Swift 6.4.

## Working on kiln

Everything is in the one [`kiln`](kiln) file. Keep it that way, and keep it compatible with Bash 3.2, the version that
ships with macOS.

```sh
bash kiln selftest         # must pass before you commit
bash kiln install          # update your installed copy
kiln skill install         # update the agent files, if the guide changed
```

The report keys and exit codes are a contract with agents. If you change one, update `skill_body` in the script and
the tables above to match.
