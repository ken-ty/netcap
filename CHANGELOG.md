# Changelog

What changed in each release, for people who use netcap. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Before 1.0.0, a minor release may break things;
each such change starts with **Breaking**.

How to keep this file: [CONTRIBUTING.md](CONTRIBUTING.md#changelog).

## [Unreleased]

### Fixed

- The `*` note under `netcap status` no longer says macOS download's pipe was verified. `dnctl` cannot show pipe 2
  once anything has been uploaded, so `status` does not confirm it: a cap whose pipe 2 alone was deleted still reads
  `on` ([docs/design.md](docs/design.md#the--on-macos-download-in-status)) (#161)

## [0.18.0] - 2026-12-06

### Added

- `netcap upgrade [<host>|all]` updates the agent on each device older than the CLI, one at a time, and keeps its boot
  behavior and WinDivert choice. `netcap install <name>` set the boot behavior again, so updating a device that capped
  at boot needed `--boot on`. `status`, `get`, and `doctor` now point to it (#157)
- `netcap status`, `get`, and `doctor` say whether each device's agent should be updated: `update` in `--json` is
  `required` (older than this CLI works with), `available` (older than the CLI), `none`, or `unknown`. `status` and
  `doctor` name the devices whose agent must be updated, and `get` also those with a newer one available. The CLI now
  knows the oldest agent it works with (0.17.0) itself; it used to be only in
  [docs/compatibility.md](docs/compatibility.md), and `get` said only that an agent differed from the CLI (#156)
- The agent adds its version to the line it prints for `status`, as it does for `get`. For an agent from 0.17.1 or
  older, `status` asks `get` (#156)

### Changed

- `netcap doctor` exits with 1 when a device has an agent that must be updated (#156)

## [0.17.1] - 2026-12-04

### Fixed

- `netcap --version` prints the release's version when netcap comes from the tarball or zip in
  [docs/host-setup.md](docs/host-setup.md), instead of `unknown`, and `netcap install` writes it into the agent. An
  archive of 0.17.0 or older still prints `unknown` (#153)

## [0.17.0] - 2026-12-04

### Added

- `netcap on <host> --up N --down N --save` makes the values the default too, and then applies them: set, then on.
  A device where saving fails is not capped (#147)
- `netcap protect --off <host>` puts back only that device, and protect goes on for the rest. Naming the protected
  device ends protect, as `--off` alone does (#145)

### Changed

- **Breaking**: `netcap on` no longer installs WinDivert. It used to ask from a terminal, and `on --yes` installed it
  without asking; `--yes` is gone (a usage error now). On a Windows device that has not decided, on caps upload only and
  names the device with the way in: `netcap install <host> --with-download`. Installing stays with install, so on
  only applies a cap (#148)
- **Breaking**: `netcap set` changes only the default. A cap in effect keeps its values, and any `--for`, until the
  next `on`. set used to apply the new values at once to a device that was capped, which also replaced values that
  `on --up --down` had given for this time only. To change the default and apply it now: `netcap on <host> --up N
  --down N --save`. set now reads back the settings (as `get` does) instead of the cap (#147)
- **Breaking**: `netcap protect --off <host>` used to ignore the host and put every device back. To do that now, leave
  the host out (#145)
- `netcap rename` no longer refuses a device protect has capped: it renames it in what protect has to put back, as it
  does in profiles. It also renames the protected device there (#145)
- `netcap uninstall` still refuses a device protect has capped, and now points at `netcap protect --off <host>`, so
  protect goes on for the others (#145)
- The netcap key line on each device names a role (`--allow full`) instead of spelling out the verbs, and the agent
  knows which verbs the role allows. A verb added later then needs a new agent but no new key line. `netcap install`
  replaces a line an older netcap wrote; a line narrowed by hand stays as it is, and `--allow read` allows
  `status get check` only. A line an older netcap wrote keeps working until then. If another controller with an
  older netcap installs its agent on the same device, that agent refuses the role line: run `netcap install <host>`
  from this one again (#146)

### Fixed

- A macOS or Linux device whose sudo speaks another language than English showed `error` instead of `no-sudo` when
  its sudoers was missing. The agent now runs sudo in the C locale and says `no-sudo` itself, so netcap no longer reads
  sudo's message. An older agent is still read as before (#149)
- A Windows device without the agent showed `error` instead of `no-agent` unless its PowerShell spoke English or
  Japanese, since netcap read PowerShell's message. When a Windows device gives no answer, netcap now asks it whether
  the agent is there (`Test-Path`, over your own key as doctor does), so the device's language does not matter. An
  agent that fails with a message about a missing file is no longer taken for a missing agent (#150)
- `netcap import --replace` refuses a file without a device protect has capped, which `protect --off` could no longer
  find (#145)

## [0.16.0] - 2026-11-09

### Added

- `netcap profile set <profile> <device>=<value> …` adds a profile, or replaces its line in place, and `netcap profile
  rm <profile>` removes one, so a profile no longer has to be written in the file by hand. set refuses what `use` would
  refuse (a device not in hosts, a value it cannot read) and changes nothing then. Both have `--json` (#141)

### Security

- On macOS and Linux, `netcap install` and `uninstall` stop with "could not make a temporary directory" unless the
  device returns exactly `/tmp/netcap.` and letters or digits. The path goes into shell commands on the device, and a
  newline in it ran the next line there as well (#139)
- The tables and `-v` / `-vv` drop control characters (except tab) from what a device returns, so a device can no
  longer move the cursor or rewrite the table with escape sequences. `--json` is unchanged: it already escapes them (#140)

## [0.15.0] - 2026-10-23

### Added

- Each row of `--json` from `status`, `get`, `check`, `on`, `off`, `set`, `use`, `protect`, and `unload-driver` has
  `os`: `mac`, `linux`, or `win`, as written in hosts, also for a device out of reach. A front end no longer needs to read
  hosts (#132)

### Changed

- `netcap protect` with no host now says whether protect is in effect instead of failing with a usage error (exit 2):
  `protecting gamepc (lifts by itself in 24m)` or `not protecting`, and with `--json`
  `{"protected": "gamepc" | null, "applied_until": <epoch seconds> | null, "devices": [...]}`. It exits 0, reads only
  `protect.json`, and asks no device. `protect <host>`, `protect --off`, and a flag such as `--up` without a host are
  unchanged (#133)
- **Breaking** With no hosts file, or one with no devices, `netcap status --json`, `get --json`, and `doctor --json`
  (for every device) print `[]` and exit 0 instead of 1. The message naming the hosts file still goes to stderr. A
  script that took exit 1 here as "no devices" should check for `[]` instead. Without `--json`, and with a named host,
  it is still 1 (#134)

## [0.14.1] - 2026-10-16

### Fixed

- On macOS and Linux, an `on` that failed partway left the steps it had done in place, and with `--for` the cap never
  lifted by itself. The device now removes what it applied and stops the timer before reporting the error. Run
  `netcap install <name>` to get this on a device (#124)

### Security

- `netcap protect` creates `protect.json` readable only by you, and SECURITY.md says that whoever can write `hosts`,
  `profiles`, or `protect.json` decides what netcap does with its key: keep those directories writable only by you (#123)
- On macOS and Linux, `netcap-check` moves from `/usr/local/bin` to the agent's root-only directory
  (`/Library/PrivilegedHelperTools`, `/usr/libexec/netcap`), and the installer removes the old copy. The forced command
  runs it for `check`, even for a key allowed only that, and on an Intel Mac with Homebrew the user can write to
  `/usr/local/bin`, so replacing it there ran any program through that key. The CLI is unchanged and the oldest agent
  does not change; update each device with `netcap install <name>` to get this (#125)

## [0.14.0] - 2026-10-10

### Added

- Windows devices can cap download too, with the WinDivert 2.2.2 driver, fetched from its official release (refused
  unless its SHA-256 matches the pinned one) and run while a cap is on. x64 only. Nothing is installed without your
  answer: run from a terminal, `netcap on` asks; `netcap on --yes` or `netcap install <name> --with-download` installs it
  without asking. Elsewhere (`use`, `protect`, scripts, `--json`, `-q`) the device is capped on upload only, as before,
  and named. Security software may flag WinDivert; see SECURITY.md and docs/adr/0001-cap-download-on-windows.md (#109)
- `netcap install <name> --without-download` removes WinDivert from a Windows device and records the refusal on the
  device, so `netcap on` from any controller stops asking. `netcap get` shows each device's choice in a `download`
  column (`enabled`, `declined`, `unset`); `netcap install <name>` without either flag keeps it (#109)
- `netcap unload-driver <host>`, a low-level command listed by the new `netcap help --all`: unloads the WinDivert driver
  now instead of at the next reboot. The device refuses while a download cap is on or another program has WinDivert
  loaded. It needs the agent from this release: `netcap install <name>` (#109)

### Changed

- The help writes what you fill in with angle brackets and what you type as is without: `netcap status [<host>|all]`,
  `netcap uninstall <host>`. Before, `[host|all]` read as if `host` were a word to type (#107)

## [0.13.0] - 2026-10-06

### Added

- `netcap protect <host> --for 30m` and `netcap use <profile> --for 30m` (the same times as `on --for`): each device
  they cap lifts the cap by itself after that long, even with the controller off. The table and `--json` show the time
  left. After protect's deadline, `netcap protect --off` puts back each device's cap from before protect, or leaves it
  uncapped if that cap's own `on --for` deadline has passed too; run it after the deadline as well. Agents from 0.11.0
  on support it (#103)

### Changed

- **Breaking** A name in hosts or profiles that breaks the name rule (letters, digits, `_ . -`, starting with a letter
  or digit), such as one written by hand with other characters, now stops netcap with the file and line. Rename it in
  the file (#97)
- `netcap rename` and `netcap uninstall` refuse a device that `netcap protect` capped and has not put back yet. Run
  `netcap protect --off` first (#100)
- **Breaking** Usage errors that netcap finds itself now exit 2, as docs/operations.md says, instead of 1: a bad or
  missing `--up` / `--down`, `--for`, `--bytes`, or `--load`, values given as positional arguments, `protect` without a
  host or with `all`, `uninstall all`, and a new name that breaks the name rule in `rename` and `install`. They are
  checked before anything is read or sent. A script that treats 1 as "bad arguments" should check for 2 (#101)
- `netcap doctor`, `netcap protect` when the protected device is out of reach, and `netcap install --ssh` when ssh
  cannot connect exit 3 instead of 1 when the only failures are devices out of reach (#101)
- **Breaking** A profile name that appears twice in profiles now stops netcap with the file and line, as a name twice in
  hosts does; before, the later line silently won. Remove or rename one of them (#102)

### Fixed

- On macOS, a cap with a decimal or a leading zero was not applied: `0.5` and `08` left the line unlimited and `010`
  capped at 8 Mbit/s, while `status` showed the value asked for. The shaper now hands dummynet whole bit/s, and
  refuses a value it cannot hold (above 2147.483647 Mbit/s) before changing anything (#96)
- `netcap protect --off` deletes its state only when every device is back. A device it could not put back (out of
  reach, failed, or no longer in hosts) stays in the state, and `--off` exits non-zero and says so on stderr; before,
  a failed device stayed capped and a second `--off` said "nothing to undo" (#100)
- `netcap protect` claims its state before measuring, so a second `protect` started meanwhile stops instead of
  overwriting it, and writes the state atomically. With no other device to cap, it says so and writes nothing,
  instead of crashing and leaving an empty state (#100)
- `netcap protect --off` puts a device that had an `on --for` deadline back with the time left, or leaves it uncapped
  if the deadline passed meanwhile; before, the deadline was lost (#100)
- A corrupt `protect.json` stops `protect` and `--off` with its path and what to do, instead of a traceback. With
  `--json`, `protect` and `protect --off` print only JSON on stdout (#100)
- `netcap use` and `netcap protect` report a device that refused or failed the change (`denied`, `no-sudo`, `error`)
  in the table and `--json`, and exit 1 (3 if every failure was out of reach); before, they showed the state read
  afterwards and exited 0. `protect` does not record such a device as capped, so `--off` leaves it as it is (#101)
- `netcap use` checks every value in the profile before sending anything: a bad value no longer leaves the devices
  before it capped (#101)
- `netcap install --ssh` refuses a destination that hosts would refuse, such as `ssh://host:2222`, with exit 2 before
  anything is installed. Before, it installed and registered the device, and then every command stopped on that hosts
  line, `uninstall` included (#102)
- Without a terminal, `netcap install --ssh user@host` names the device `host`; before, it took `user@host`, which the
  name rule refuses (#102)
- hosts, profiles, and a file for `netcap import` that start with a UTF-8 BOM, as Windows PowerShell 5.1 writes them,
  are read correctly (#102)
- Completion finds the command after a global option (`netcap -q on <TAB>`, `netcap --json status <TAB>`), completes
  profile names for `use`, and no longer offers `all` to `protect`, `uninstall`, and `rename`, which refuse it. The
  README says zsh needs `compinit` before the completion script (#102)
- `netcap profiles` shows entries for devices that are not in hosts, and names them; before, it hid them (#102)
- `netcap uninstall` keeps the agent when it cannot read the keys file on the device, and says so; before, it took a
  failed read for "no other controller" and removed an agent another controller may still use (#102)
- Running the CLI from a clone works on Python 3.8, which has no `str.removeprefix` (#102)
- The agent refuses arguments to verbs that take none (`status 5`) instead of passing them to sudo, which netcap showed
  as `no-sudo` (#102)
- On macOS, the boot job of `--boot on` waits up to a minute for `/etc/pf.conf` when it starts before `com.apple.pfctl`
  loads it; before, it failed and left the device uncapped until the next `on`. When something else disables pf
  (`pfctl -d`), `status` says `partial` instead of `on`, and `on` enables pf again. Installing again with `--boot on`
  keeps the cap in effect and its `--for`, as on Linux; before, it applied the default and cancelled the deadline (#102)
- On Linux, `install.sh --boot off` works without systemd (a container, for example), and `--boot on` says it needs
  systemd before changing anything. A failed `expire` at the `--for` deadline is tried again a minute later, instead of
  leaving the cap on (#102)
- On Windows, `status` and `check` print numbers the way the CLI reads them (`0.5`, not `0,5` under de-DE), `status`
  works with an empty deadline file, and `uninstall.ps1` removes links in its folder before deleting the folder, so it
  never deletes what they point to (#102)
- The device-side fixes above need each device updated with `netcap install <name>` (add `--boot on` for a device that
  has it). None of them changes what the CLI sends, so the oldest agent the CLI works with does not change (#102)

### Security

- `netcap import` writes the exporting machine's name into hosts and profiles only if it is a plain name: a newline in
  it added lines that were never checked. The completion script passes only names that follow the name rule to
  `compgen`, which ran a name like `$(…)` in hosts as a command when you pressed TAB (#97)
- The agent refuses `check --bytes` outside 1 to 100000000 (100 MB), so a key allowed only `status get check` can no
  longer make a device transfer as much as it asks; `netcap check --bytes` says so before sending. This narrows what
  the agent accepts, but the CLI never sends what it refuses, so the oldest agent the CLI works with does not change.
  Update each device with `netcap install <name>` to get the limit there (#98)
- On Windows, `install.ps1` takes over an existing `C:\ProgramData\netcap`: Administrators now own the folder and
  everything in it, and entries someone else added to it or to files in it are removed. Before, a standard user who
  created the folder before the install could still change the scripts that run as Administrator. A link in the
  folder is refused. Run `win\install.ps1` (or `netcap install`) again to apply this to an existing install (#99)

## [0.12.0] - 2026-10-06

### Added

- `netcap help [<command>|exit-codes]`, `netcap version`, `-q` / `--quiet` (before or after the command), and
  `netcap completion bash|zsh`, which also completes the names in hosts (#82)

### Changed

- When the only failures are devices out of reach (ssh could not connect, or timed out), netcap exits with 3 instead
  of 1, so a script can try again later. docs/operations.md lists the exit codes (#82)

### Fixed

- `status` said `off in 0m` for a cap whose `--for` deadline had passed but that the device had not lifted yet;
  it now says `due, lifting soon` (#80)

## [0.11.0] - 2026-10-02

### Added

- `netcap protect <host> [--up N --down N]` caps every other device and shows `<host>`'s check before and after;
  `netcap protect --off` puts each device back as it was. With `--load MB` the others load the line meanwhile,
  and the result says whether latency on `<host>` improved (#73, #77)
- `netcap on <host> --for 30m` (or `2h`, `1h30m`; 1 minute to 24 hours): the device lifts the cap by itself after that
  long, even with the controller off. `status` shows the time left. It needs the agent from this release on each device:
  run `netcap install <name>` (#71, #72)

### Changed

- **Breaking** `netcap uninstall <name>` removes only this controller's key and, on macOS / Linux, its ssh user from the
  device's sudoers. The agent stays while another controller's netcap key is on the device, and goes with the last one.
  To remove everything at once, run the device's `uninstall.sh` (Windows: `uninstall.ps1`) (#70)
- Installing on a macOS or Linux device as another ssh user adds that user to its sudoers instead of replacing the
  previous one, so each controller may log in as its own user. Update the CLI on every controller first: 0.10.0 and
  earlier still replace the list. `uninstall.sh --user` removes one user (#68)

### Fixed

- IPv6 is treated like IPv4: LAN (`fc00::/7`, `fe80::/10`), loopback, multicast, ICMPv6, and DNS pass through the cap.
  Before, Linux capped all IPv6, and macOS and Windows capped IPv6 toward the LAN. Run `netcap install <name>` and then
  `netcap on <name>` again to apply it; a Windows device left capped shows `partial` until then (#67)
- `netcap install --ssh` from a Windows controller running from a git clone failed on macOS and Linux devices:
  the clone had CRLF line endings, which bash on the device cannot read. The device side now goes out with LF (#65)
- The Quick Start adds `brew trust ken-ty/netcap`: Homebrew 7 refuses to load a formula from a tap you have not
  trusted, so `brew install netcap` failed (#60)
- On a Windows device whose sshd uses its default shell (`cmd.exe`), every request was denied: `cmd.exe` split the
  verbs after `--allow` in the netcap key's line. Run `netcap install <name>` to update the agent there (#59)

## [0.10.0] - 2026-10-01

### Added

- `-v` (`--verbose`) prints what the table leaves out, one block per device after the table, and the whole output
  of a device that failed. `-vv` also prints the raw output of every device. `netcap doctor -v` also shows the
  options on the netcap key's line, and this controller's version, config directory, and key. Its `--json` gains `options` (#54)
- This CHANGELOG (#53)

### Changed

- **Breaking** `-v` means `--verbose`, as in ssh, curl, and flutter. The version is `-V` or `--version` (#54)

### Removed

- **Breaking** `--raw`. Use `-vv` (#54)

## [0.9.1] - 2026-10-01

### Added

- [docs/compatibility.md](docs/compatibility.md): which agent versions each CLI release works with (#51)

### Fixed

- `netcap install` and `uninstall` remove the temporary directory on the device when scp fails (#47)
- A failure to create the temporary directory on Windows is reported instead of crashing with IndexError (#49)

## [0.9.0] - 2026-10-01

### Added

- `netcap doctor` finds devices where the netcap key has no forced command (#41)
- [SECURITY.md](SECURITY.md): the threat model and how to report a vulnerability (#40)

### Fixed

- Linux: `on` waits up to 3 seconds for the default route instead of failing while systemd-networkd restarts (#43)

### Security

- **Breaking** ssh offers only the netcap key. Before, ssh-agent's keys went first, and a device that trusted
  the user's own key ran the request in a normal shell, outside the forced command. A device added to `hosts`
  by hand now needs `netcap install` (#39)

## [0.8.0] - 2026-09-28

### Added

- `netcap export` and `netcap import`: hosts and profiles as JSON, with no keys (#27)
- Docs: [why](docs/why.md) (#33), [vision](docs/vision.md) (#33), [platforms](docs/platforms.md) (#26),
  and [operations](docs/operations.md) (#25)

### Changed

- The agents refuse a cap of 0 too, not only the CLI (#25)

## [0.7.1] - 2026-09-25

### Fixed

- `netcap install` from brew writes the version into the agents, instead of leaving it at "unknown"

## [0.7.0] - 2026-09-25

### Added

- `netcap install`, `uninstall`, and `rename` (#19)
- `netcap on` prints how to undo it

### Changed

- The Quick Start starts on your own line, with `netcap install` (#20)

### Fixed

- A cap of 0 is an error and changes nothing. dummynet on macOS read 0 as unlimited, the opposite of what was
  asked. Use `off` to lift a cap

## [0.6.0] - 2026-09-25

### Added

- Linux as a capped device, up and down (tc) (#12)
- Help and errors in Japanese under a Japanese locale

### Changed

- English is the source of truth for the docs and the CLI output; Japanese is a translation

## [0.5.0] - 2026-09-25

### Added

- `netcap --version` (`-v`) (#10)

## [0.4.0] - 2026-09-25

### Added

- Windows as a capped device, upload only (NetQosPolicy) (#8)
- The MIT license (#7)

## [0.3.0] - 2026-09-25

### Added

- A Homebrew formula: this repository is its own tap (#3)

### Changed

- **Breaking** Devices and profiles live in `~/.config/netcap/` (#4)
- **Breaking** Commands reach devices through `netcap-agent`, and each device's forced command decides what is
  allowed (#5)

## [0.2.0] - 2026-09-25

### Security

- The shaper lives where only root can write, and touches only its own pf anchor and pipes (#1)

## [0.1.0] - 2026-09-23

### Added

- The `netcap` CLI, with verbs shaped after tailscale's, and the macOS shaper (pf + dummynet)

[Unreleased]: https://github.com/ken-ty/netcap/compare/v0.18.0...HEAD
[0.18.0]: https://github.com/ken-ty/netcap/compare/v0.17.1...v0.18.0
[0.17.1]: https://github.com/ken-ty/netcap/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/ken-ty/netcap/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/ken-ty/netcap/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/ken-ty/netcap/compare/v0.14.1...v0.15.0
[0.14.1]: https://github.com/ken-ty/netcap/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/ken-ty/netcap/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/ken-ty/netcap/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/ken-ty/netcap/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/ken-ty/netcap/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/ken-ty/netcap/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/ken-ty/netcap/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/ken-ty/netcap/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/ken-ty/netcap/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/ken-ty/netcap/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/ken-ty/netcap/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/ken-ty/netcap/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/ken-ty/netcap/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/ken-ty/netcap/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/ken-ty/netcap/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ken-ty/netcap/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ken-ty/netcap/releases/tag/v0.1.0
