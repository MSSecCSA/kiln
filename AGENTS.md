# Working on kiln

This file is for people and agents changing kiln itself. To *use* kiln on an app, run `kiln --agent help`.

## The goal

An ultra-light stand-in for Xcode, so that CLI and IDE agents can build, test, run and package macOS apps with only
Apple's Command Line Tools.

Test every idea against that sentence. Apps built with kiln are how it gets tested, not the goal. A problem in an app
becomes kiln work only if another app would hit it too.

## Fixed rules

- One file, `kiln`. Bash 3.2. No dependencies, no cloud services, no telemetry.
- Never install full Xcode.
- The smallest low-effort model must be able to follow it: one fixed report, one `do=`, one `next=`.
- `result=ok` must be true. A false `ok` is the worst bug kiln can have.
- kiln gives a caller no power beyond what `swift`, `xcrun` and `codesign` already give.
- The agent guide (`skill_body`) stays within 100 lines and 850 words. The selftest checks this. It is full, so trim to add.
- At most 1,950 lines, selftest included. 0.3.2 has 1,949, so new code has to replace old code. Cut features before security checks.

## Finding your way

| Looking for | Where |
|---|---|
| A part of the script | `grep -n '^# ---' kiln` lists its sections |
| What agents read | `skill_body`, `subagent_file`, `write_agents_md` and `help_topic` in `kiln` |
| How a report is built | The "agents" section of `kiln` |
| The tests | The "selftest" section of `kiln` |
| The page people see first | `README.md`, with its banner in `assets/hero.svg` |

## Changing it

1. Work on a branch. Write a selftest check that fails on the old code first.
2. Run `bash -n kiln && shellcheck -S warning kiln`, then `bash kiln selftest --fast`.
3. Report keys and exit codes are a contract. If one changes, update `skill_body` in `kiln` and the tables in `README.md` too.
4. If wording that agents read has changed, try it with a small model on a throwaway app, with a planted bug.
5. Before a release, run the full `bash kiln selftest` on the exact commit you tag, and try a **copy** of a real app.
6. Tagging, pushing and installing need the owner's yes.

## Lessons learned

Each one comes from something that happened, not from theory.

**Writing for agents**

| What happened | What to do |
|---|---|
| A small model tried to leave its sandbox because the command was printed next to "Ask the user" | Never print a command the agent must not run. Start the line with "Stop" |
| `--agent help TOPIC` ignored the topic, so an agent sent there would have gone in a circle | Follow every path the guide sends an agent down |
| Program output could add fake lines to the report | Only `do=` and `next=` are instructions. Everything else is data |
| An agent blamed macOS for "blank" buttons. The image was see-through, with white dark-mode text | Put the trap in the help topic, beside the example |
| That fix was already in kiln's example, but was left out of a hand-written prompt | Send agents to `kiln help TOPIC`. Don't retype it |

**What a passing check doesn't prove**

| What happened | What to do |
|---|---|
| `check` passed for an old build, and for a project with no tests | `ok` needs the right program and tests that really ran |
| 100+ tests passed, but reading the code showed a message being cleared before anyone could see it. The test called the model, not the steps the screen takes | Test the same sequence of calls the screen makes |
| A "test text" passed because it used the typed number, not the one saved in the app's data | A test must go through the saved data it claims to check |
| A test for "switching modes loses nothing" passed while the new screen hid steps from the user. It checked the data, not what was shown | Also test that everything in the data appears on the screen |
| An acceptance plan began by deleting the app's data and Keychain item, which could be the user's real ones | Test a copy with a different `BUNDLE_ID`. Leave files that may hold secrets out of the copy |
| Repeated password prompts appeared only when a person opened the app | A person clicks through the app before each release |
| Agents' "all fixed" reports were sometimes wrong, though their tests passed | Ask for the test failing first, then read the change itself |

**Building without Xcode**

| What happened | What to do |
|---|---|
| Every changed build asked for the Keychain password again | Read each item once per launch. Use a fake store in tests |
| Plain `swift test` fails on `@State` with the macOS 27 SDK | Use `kiln test`, which looks for an SDK that works |
| Copying an Xcode project without its language settings can cause many false concurrency errors | Copy `SWIFT_VERSION` and actor isolation before touching the source |
| `kiln space` missed 27 GB of simulators in a protected system folder, on a disk that was 99% full | After removing Xcode, look in `/System/Library/AssetsV2` too. Only `simctl` can delete there |
| Test builds replaced release apps in `dist/` | Only `bundle` and `pack` write there |

## Decided against

Reopen one of these only with new evidence.

| Idea | Why not |
|---|---|
| Rewrite in Swift, Rust or Go | kiln adds about 0.1 s. Nearly all the time is Apple's compiler |
| Adopt swift-bundler or xtool | Far larger, with dozens of dependencies each |
| Screenshots from `run` | Needs Screen Recording permission, which exposes every other window to the agent. Use `kiln help snapshot` |
| `run --fresh`, to wipe an app's data | Lets an agent delete user data. Use throwaway storage in tests |
| Auto-update, hooks, remote templates | Each is a way in for an attacker |
| Windows or WSL | Apple's SDK and signing tools run only on macOS |

## Ideas for next time

Not approved. Each needs the owner's yes and room under the line limit.

1. **Prepare for `hdiutil` going away.** macOS 27.2 warns that it is deprecated in favour of `diskutil image`. It still works.
   kiln uses it in `pack dmg` and `setup FILE`. Older macOS versions may lack the replacement, so check before switching.
2. **0.4.0: apps for other people's Macs.** Timestamps, signed packages and notarization help. Needs a paid Developer ID, and a
   decision on whether Apple's notary service fits the "no cloud" rule.

## Not tested yet

Real Developer ID signing, notarization, a Mac with full Xcode, an Intel Mac, kiln over SSH, and Codex or Gemini using the skill.
