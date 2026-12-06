# Compatibility

English · [日本語](compatibility.ja.md)

The CLI on the controller and the agent on each device come from the same release but are updated separately:
`netcap install <name>` writes the CLI's version into the agent, one device at a time. This page records which agents
each CLI release works with.

## The rule

- Before 1.0, a minor release (0.x.0) may need a newer agent. A patch release (0.x.y) does not
- When a release needs a newer agent, it raises the minimum in the table below and `MIN_AGENT` in `bin/netcap`, and
  says so in its tag message. Update the devices with `netcap upgrade`
- The CLI knows the minimum. `netcap status`, `get`, and `doctor` name each device whose agent is older than it, and
  `get` also those older than the CLI itself ([host-setup.md](host-setup.md#agent-and-update--the-agents-version-and-whether-to-update-it))

Raise the minimum when a release changes any of these:

- The verbs the agent accepts, their arguments, or the `key=value` line it prints
- The forced-command line in the device's keys file ([host-setup.md](host-setup.md#the-capped-device-decides-what-is-allowed)):
  a line written by an older CLI may not allow a new verb
- What the installer puts on the device, and where ([host-setup.md](host-setup.md#where-the-scripts-are))

## Oldest agent each CLI works with

| CLI | Oldest agent | Notes |
| --- | --- | --- |
| 0.18.0 | 0.17.0 | The agent adds `agent=` to its `status` line. An older agent's `status` line has no version, so the CLI asks `get` for it. Update with `netcap upgrade` |
| 0.17.1 | 0.17.0 | The device side is unchanged since 0.17.0 |
| 0.17.0 | 0.17.0 | The key line names a role (`--allow full`), which only an agent from this release reads; the shaper's `set` leaves a cap in effect alone; the agent says `no-sudo` itself. An older agent with the key line it came with still answers every verb this CLI sends, but its `set` applies the new values to a cap in effect at once, and a refusal from sudo in another language reads `error`. Update with `netcap install <name>` |
| 0.16.0 | 0.11.0 | The device side is unchanged since 0.15.0; `profile set` and `profile rm` only edit the profiles file |
| 0.15.0 | 0.11.0 | The device side is unchanged since 0.14.1 |
| 0.14.1 | 0.11.0 | The CLI sends nothing new. The device side has fixes (a failed `on` rolls back; `netcap-check` moves to the root-only directory); an older agent keeps those bugs. Update with `netcap install <name>` |
| 0.14.0 | 0.11.0 | For the verbs 0.11.0 has. Windows download (WinDivert) and the low-level `unload-driver` need an agent from this release: an older Windows agent reports download as `unsupported`, and answers `unload-driver` with "unknown verb", for which the CLI says to update. `netcap install <name>` updates the agent and adds `unload-driver` to the key line netcap wrote |
| 0.13.0 | 0.11.0 | The CLI sends nothing an 0.11.0 agent refuses: `protect --for` and `use --for` send `on --for`. The device side has fixes (macOS decimal caps, Windows install ACL, the `check --bytes` limit, and the 0.12.0 review); an older agent keeps those bugs. Update with `netcap install <name>` |
| 0.12.0 | 0.11.0 | The device side is unchanged since 0.11.0 |
| 0.11.0 | 0.11.0 | `on --for`, the `until=` / `left=` fields, and the installer changed. An older agent still answers `status` `get` `on` `off` `set` `check`, refuses `--for` without changing anything, and keeps the IPv6 and cmd.exe bugs. Update with `netcap install <name>` |
| 0.10.0 | 0.9.0 | The device side is unchanged since 0.9.0. `netcap get` points out these agents as different from the CLI; that is expected |
| 0.9.1 | 0.9.0 | The device side is unchanged since 0.9.0 |

Releases before 0.9.1 did not record this. A device with an agent older than 0.9.0 should be updated with
`netcap install <name>`.
