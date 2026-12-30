# Changelog

All notable changes to `tuxctl` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.5] - 2026-12-30

A maintenance release: ratatui 0.30, crossterm 0.29 and signal-hook 0.4,
with fewer dependencies in the normal build, and `serde_json` 1.0.157 for
three RustSec advisories. Nothing changes on screen.

### Changed

- ratatui 0.30, crossterm 0.29 and signal-hook 0.4. ratatui is built
  without its default features (only crossterm, underline colors and the
  layout cache), so a normal build pulls in 84 packages instead of 92.

### Security

- `serde_json` 1.0.157 (from 1.0.151) for RUSTSEC-2026-0649, -0650 and
  -0659, and `serde`/`serde_core` 1.0.230, since `serde_core` 1.0.229 was
  yanked. tuxctl parses JSON only from `journalctl --output=json` into
  `Value`, and journal field names cannot take the form these advisories
  need, so they were not reachable; `cargo-deny` fails on them all the same.

### Internal

- ratatui now skips control characters when it renders a span itself; the
  sanitize tests check what it still passes through (bidi overrides) and
  write control characters into cells directly, so `sanitize_buffer` stays
  covered. The RUSTSEC-2024-0436 ignore for `paste` is dropped with ratatui
  0.29.
- A coverage job in CI, reported to Codecov.
- Pinned GitHub Actions updated, among them `cargo-deny-action` 2.1.5 and
  `zizmor-action` 0.9.2.
- Clippy's `unnecessary_lazy_evaluations` (new in Rust 1.101) is fixed in the
  GPU fan percentage.

## [0.3.4] - 2026-10-03

NVIDIA GPUs on the proprietary driver now work from a release download: a new
x86_64 glibc binary (glibc 2.28 or newer) loads NVML, and the static binaries
say on the GPU card why they cannot. NVML's 20 MiB are freed once the
Overview has been hidden for 10 seconds. Also documentation at
<https://seqat.github.io/tuxctl/>, AUR packages, and hardening of
`tuxctl` itself and of the release workflows (pinned actions, build
attestations, no third-party toolchain action).

### Added

- Documentation at <https://seqat.github.io/tuxctl/>: installation and
  verification, each screen, every key, temperatures and GPUs, optional setup,
  design, performance and development. The README is now a short
  introduction that links to it.

- AUR packaging in `packaging/aur/`: `tuxctl` builds from the crates.io
  source against glibc (NVIDIA GPUs through NVML with `nvidia-utils`), and
  `tuxctl-bin` installs the static release binary.

- `tuxctl` is published on crates.io, from v0.3.3 on: `cargo install tuxctl
  --locked` builds against glibc and can show NVIDIA GPUs through NVML.

- An x86_64 glibc release binary, `tuxctl-x86_64-unknown-linux-gnu.tar.gz`,
  next to the static ones. It is linked against glibc 2.28 (manylinux_2_28),
  so it runs on RHEL 8, Debian 10, Ubuntu 20.04 and newer, and unlike the
  static binaries it can load NVML for NVIDIA GPUs on the proprietary
  driver. It is covered by `SHA256SUMS` and the build provenance attestation
  like the others.

- The static binaries say on the GPU card why an NVIDIA GPU on the
  proprietary driver shows no temperature or usage ("NVML needs a glibc
  build"), instead of leaving it to Help and `--check`.

### Changed

- NVML is closed once the Overview has been hidden for 10 seconds, and
  loaded again when it is shown. This also applies to GPUs with RTD3, where
  NVML is already shut down after every reading but the library kept its
  memory; closing it makes no call to NVML, so it cannot wake the GPU. It held
  about 20 MiB until `tuxctl` exited (`nvmlShutdown` frees none of it); RSS
  on other screens drops from about 31 MiB to about 11 MiB, and the first
  reading back on the Overview takes about 40 ms instead of about 12 ms.
  Measured on a GPU that cannot runtime-suspend; unloading on RTD3 GPUs is
  covered by tests but untested on real hardware.

### Fixed

- `journalctl`'s error output is discarded instead of piped. The pipe was
  only read once the journal stream ended, so enough warnings could fill it
  and stall the Logs screen.

### Security

- `tuxctl --check` removes control characters and bidirectional overrides
  from its report, as the screens already did. Disk and network adapter
  models come from device firmware, so a USB device could otherwise send
  escape sequences to the terminal.
- Quitting waits at most 2 seconds for the background workers. Reading a
  process's command line waits on that process's memory lock, which another
  local user can hold indefinitely (for example through a stalled FUSE
  mapping); `tuxctl` restored the terminal but then never exited.
- `systemctl` and `journalctl` run from `/usr/bin` or `/bin` when they are
  there, and only otherwise from `PATH`. A root `tuxctl` started with a
  user's `PATH` (`su` without `-`) could run a same-named program from a
  directory that user can write.
- Command lines are read up to 4 KiB per process; longer ones end in `…`.
  Before, another local user could make `tuxctl` hold megabytes per process
  by starting processes with huge argument lists.
- A security policy (`SECURITY.md`) with private vulnerability reporting
  through GitHub.
- Release archives carry a build provenance attestation:
  `gh attestation verify <archive> --repo Seqat/tuxctl` confirms that the
  release workflow built it from this repository.

### Internal

- Issue forms for bugs (asking for `tuxctl --version` and `tuxctl --check`)
  and feature requests, links to private security reports and the
  documentation instead of blank issues, and a pull request checklist.
- Every module except the unit-test files starts with a short `//!` summary of what it does, so the
  code can be navigated from `cargo doc --document-private-items`.
- A release checklist (`RELEASING.md`): preparing, checking, merging,
  tagging, verifying what publishing starts, and what to do when a step
  fails.
- A contributing guide (`CONTRIBUTING.md`). Large unit-test modules live in
  sibling `tests.rs` files (for example `src/ui/tests.rs`), following its
  rule: a file over 500 lines whose tests are at least half of it, or whose
  tests alone exceed 1000 lines. Nine files moved; the tests are unchanged.
- Every `unsafe` block states why it is sound, enforced by clippy
  (`undocumented_unsafe_blocks`); code outside tests may not use `unwrap`,
  `expect`, `panic!` or `unreachable!`, and the two `unreachable!` left are
  gone.
- Tests for hostile `/proc/<pid>/stat` names (a name imitating the fields
  after it cannot change the start time used to verify signal targets),
  malformed stat lines and huge command lines.
- Every GitHub Action is pinned to a commit, and checkouts do not keep the
  repository token. A new Security workflow runs `cargo-deny` (RustSec
  advisories, licenses, sources) and `zizmor` (workflow audit) on every push
  and weekly; Dependabot proposes weekly dependency and action updates after
  a 7-day cooldown.
- Workflows install Rust with the runner's preinstalled `rustup` (minimal
  profile, the same versions as before) instead of
  `dtolnay/rust-toolchain`. That action is only published as moving
  branches, so its pinned commit drifted from its `# master` comment and
  failed zizmor's `ref-version-mismatch` audit on every upstream push.
- Publishing a GitHub release also publishes the crate on crates.io through
  Trusted Publishing (no stored token); other runs of the release workflow
  check the package with `cargo publish --dry-run`.
- The package lists keywords and the `command-line-utilities` category.

## [0.3.3] - 2026-09-30

A redesigned Overview: responsive cards with temperatures, GPU usage, power,
swap, every local filesystem and colors by load. Also a greyed-out background
behind popups, and safer keys: **`SIGTERM` now needs `Shift+T`**, and `q`
asks before quitting. There were no 0.3.1 or 0.3.2 releases.

### Added

- Component temperatures on the Overview, in the card titles and on the
  disk and interface rows. Sources are the kernel's hwmon drivers
  (`coretemp`, `k10temp`, `zenpower`, `amdgpu`, `radeon`, `nouveau`,
  `i915`, `xe`, `nvme`, `drivetemp`, network adapters and their PHYs), plus
  CPU thermal zones on systems without a CPU hwmon driver. Components
  without a sensor show nothing; `–` marks a known sensor without a value,
  such as a runtime-suspended GPU, which is never woken to be read.
  Sensors are read at most every 2 seconds, whatever the sampling interval,
  and rediscovered (at most every 30 s) when one stops working.
- GPU usage on the Overview: a utilization graph, utilization, VRAM use and
  fan speed, with the power in the card title. `amdgpu` reports through
  sysfs, `nouveau` reports power and fan, and Intel GPUs report none of
  these.
- NVIDIA GPUs on the proprietary driver report temperature and usage
  through NVML, loaded at run time from the driver's `libnvidia-ml.so.1`
  when such a GPU is found; NVML's slowdown temperature is their critical
  limit. NVML adds about 20 MiB of private memory (RSS +24.7 MiB) and a
  thread; utilization and power are read on every sample and temperature,
  VRAM and fan every 2 seconds, about 0.35 % of a core at 1 s and 0.65 % at
  250 ms on the reference machine. `--no-nvidia-temperature` leaves it
  unloaded. NVML stays initialized only when the GPU cannot
  runtime-suspend; with RTD3 it is initialized for each reading and only
  while the GPU is awake. The static release binaries cannot load NVML;
  use a glibc build such as one built with `cargo install`. Help shows
  whether NVML is used.
- CPU package power in the CPU card title where this user can read it:
  from the out-of-tree `zenpower`, or from RAPL energy counters, which are
  root-only unless an administrator makes them readable (the README shows
  a narrow udev rule and its security trade-off). `tuxctl` asks for no
  privileges.
- Swap use on the Memory card, and every local filesystem on the Storage
  card instead of only `/`: one line per block device (btrfs subvolumes
  appear once), at most 8, leaving out network, FUSE and loop mounts.
- `tuxctl --check` prints which sensors `tuxctl` finds (value and origin,
  such as `k10temp Tctl` or `NVML`) and what would enable the missing ones:
  `drivetemp` for SATA disks, readable RAPL counters for CPU power, or a
  glibc build for NVIDIA GPUs. The README gathers these steps under
  "Optional setup".
- The screen behind a popup (main menu, About, Help, details, signal
  confirmation) is greyed out so the popup stands out.

### Changed

- **Breaking:** `SIGTERM` is now requested with `T` / `Shift+T` instead of `t`.
  Keys that change the system or persistent state (signals, pins) use `Shift`;
  navigation, sorting, views, search and menus stay on plain keys. A plain
  `t` does nothing.
- `q` no longer quits straight away: it opens the main menu with Exit
  selected, and `Enter` or `q` again quits (`Esc` cancels). `Ctrl+C` still
  quits immediately. A pending signal confirmation is cancelled.
- The Overview is a set of cards that uses the whole terminal: CPU, GPU,
  Memory, Network, Storage and Pinned, each with its model and temperature
  in the title and, for CPU, GPU, Memory and Network, a graph as wide as
  the card. At 150 columns and more they form a 2×2 grid with Storage below
  and Pinned on the right; at 100–149 columns Storage and Pinned sit side
  by side under the grid; narrower terminals stack the cards in priority
  order, with the graphs in the card titles unless the terminal is tall
  enough for them inside the cards. Hostname, kernel, uptime and process
  counts moved into the top border.
- Utilization values, graphs (column by column), pinned processes' CPU and
  temperatures are colored by band: light blue below 10 %, green below
  65 %, yellow below 80 %, orange below 95 %, red above. Temperatures are
  placed as a share of the driver's critical or maximum temperature, or of
  an assumed limit per component type when the driver reports none (CPU
  and GPU 95 °C, NVMe 80 °C, other disks 60 °C, network adapters 100 °C).
  The colors follow what the terminal supports (`COLORTERM`, `TERM`): true
  color, 256 colors, or the 16 basic colors.
- Graphs keep 240 samples instead of 60 and show as many as fit the card.
  The Network graph follows the interface in the card's title and uses a
  logarithmic scale, so one spike no longer flattens everyday traffic.
  Cards side by side are equally wide, so their graphs span the same time.
- A short Overview gives up the optional rows first (the per-CPU grid,
  other GPUs and interfaces, memory modules), then graph height, then
  Pinned and Storage rows (with a count of what is left out), and only
  then whole cards.
- Temperatures, GPU usage, CPU power and filesystem use are read only
  while the Overview is visible; other tabs keep the last values, and
  returning to the Overview reads them at once.

### Fixed

- Overview storage rows no longer cut a device label short (for example to
  `NVMe…`) at the one width where only the label would have fit.

### Internal

- Key bindings live in one table per input mode (`src/keymap.rs`), and UI
  colors are named by meaning in one place (`src/ui/theme.rs`), as groundwork
  for configurable keys and themes.
- The hardware inventory records the canonical sysfs path of GPUs, disks and
  network adapters; temperatures are matched to components by that path.
- Temperature, GPU and mount discovery are tested against fake sysfs and
  procfs data, and NVML sits behind a small trait so the sampler's
  decisions are tested without the library or the hardware.
- `measure.py` and `rss.py` quit through the new exit menu (`q` `q`), and
  the startup RSS limit of `measure.py --check` is 35 MiB, since `tuxctl`
  uses about 30 MiB when it loads NVML.

## [0.3.0] - 2026-09-23

Tracking and interaction: pin processes, filter views, change the sampling
interval while running, and see disk I/O and RAM/network trends. Also fixes
a terminal escape injection from system data shown by `tuxctl`.

### Added

- `+` and `-` change the sampling interval while `tuxctl` runs, through the
  same presets as `--interval` (`250ms` to `60s`). The current interval is
  shown as `⟳ 1s [-] [+]` in the top-right corner, and the buttons can be
  clicked. Running collectors switch without a restart; rates stay correct because they are computed from the actual time
  between samples.
- Overview storage rows show each disk's read and write throughput next to
  the device, from one read of `/proc/diskstats` per sample. Partitions, loop, zram, device-mapper
  and md devices are not listed; their I/O shows up on the physical disks.
- Process pinning: `P` pins the selected process to the top of the Processes
  list (up to 8), `Shift+↑`/`Shift+↓` (or `Alt`) or the `▲`/`▼` controls
  on a pinned row reorder pinned processes.
  Sorting applies below the pinned rows; during a search, non-matching pinned
  rows stay visible but dimmed. Pins follow the process identity
  `(PID, start time)`, so a reused PID never inherits one. A pinned process
  that exits is shown as `exited` for 5 seconds, cannot be signaled, and is
  then removed. The Overview System panel lists pinned processes with their
  CPU and memory.
- Overview shows RAM usage and network traffic trends next to the existing CPU
  history: sparklines of the last 60 samples, the network one scaled to its
  peak and counting only the interfaces the Overview lists. Like the CPU
  history, they start over when the interval changes.
- View filters on `v`: Processes hide kernel threads; Services show all
  units, loaded units (hiding `not-found`), or failed units; Logs show a
  minimum priority of notice, warning, or error. They combine with the search,
  stay visible in the status line, and `Esc` clears the search first, then
  the view.
- A main menu on `Esc`, opened when there is no dialog, search, or view filter
  to clear. It has an About page (version, license, source, minimum Rust
  version) and Exit, and works with the keyboard and the mouse.

### Changed

- `Esc` with nothing to close or clear opens the main menu instead of doing
  nothing. The menu starts on About, so an extra `Enter` does not quit.
- The Overview CPU history starts over when the interval changes, so its time
  span stays accurate.
- The Help overlay lists every binding and is sized to its content.

### Fixed

- While typing a search on Processes, Services, or Logs, `↑`/`↓` and
  `PageUp`/`PageDown` now move through the matches. Previously they were
  ignored, so `Enter` opened whichever row happened to stay selected.
- Processes whose name is not valid UTF-8 are listed and can be signaled.
  Previously any user could hide a process from `tuxctl` by giving it such a
  name.

### Security

- Control characters and bidirectional overrides in process names, command
  lines, journal messages, unit descriptions, interface names, and other
  system data are no longer sent to the terminal. Another local user could
  otherwise embed escape sequences, for example to overwrite the clipboard
  of whoever views the Processes or Logs screen (OSC 52) or to reset the
  terminal. Affected cells now show `�`.

### Internal

- Collectors take their sampling period from the shared control primitive,
  so it can change while they run.
- `measure.py --check` derives the idle redraw limit from `--interval`; CI
  and the performance workflow also measure at `250ms`. `smoke.py` covers the
  main menu and the interval keys.

## [0.2.7] - 2026-09-23

Performance, documentation, and release hardening before v0.3.0. No new keys
or screens.

### Added

- Statically linked (musl) binaries for x86_64 and aarch64 Linux, with
  `SHA256SUMS`, are attached to each GitHub release.
- README: quick start, binary installation with checksum verification,
  measured performance numbers, and an architecture overview
  (`docs/performance.md` has the method and history).

### Changed

- Release builds use link-time optimization and stripped symbols: the binary
  is about 35 % smaller (1.27 MB instead of 1.94 MB for x86_64 glibc) and uses
  about 200 KiB less memory. CPU usage and redraw rates are unchanged.

### Fixed

- SIGTERM, SIGHUP, and SIGINT no longer leave the terminal in raw mode on the
  alternate screen with mouse capture enabled. `tuxctl` now quits as with `q`,
  restores the terminal and stops `journalctl`, then exits by the signal. A
  second signal while the first is being handled terminates immediately.
- Builds for musl targets no longer emit a deprecation warning.

### Internal

- CI runs the pty smoke test and the redraw-rate guards (`measure.py --check`)
  on every push and pull request, and lists the crate package contents. A
  manual workflow runs the full measurements and a 15-minute RSS check.
- `measure.py` writes JSON, uses an exactly paced log storm, and also reports
  time to first frame, input latency during a storm, and RSS growth with a
  full log ring. `rss.py` gains `--every`, `--json`, and `--max-growth`.
- `smoke.py` checks that `journalctl` starts only when the Logs tab is
  visited, that no process is left behind after exit, and SIGTERM/SIGHUP
  shutdown.
- Integration tests for the command line; the crate package excludes
  screenshots and development tooling.

## [0.2.5] - 2026-09-23

Groundwork for v0.3.0, plus a few small features pulled forward.

### Added

- `--interval <DURATION>` sets the sampling interval for CPU, memory and
  network (`250ms` to `60s`; default `1s`). Process scans stay at most once
  per second and `systemctl` at most every 5 seconds.
- `-h`/`--help` and `-V`/`--version`.
- The Overview CPU history states the time span its sparkline covers.
- The process detail view shows whether a process is a kernel thread.
- Journal timestamps are shown in local time; the log detail view includes
  the full date and UTC offset.
- CI on GitHub Actions (fmt, clippy, tests, MSRV 1.88) and development
  scripts for pty smoke tests and CPU/RSS/redraw measurements
  (`scripts/`, opt-in `redraw-counter` feature).

### Changed

- The process sort indicator is shown at every terminal width.
- Stale markers use each collector's own sampling period.

### Fixed

- Status lines no longer hide an active search or filter: on Processes a
  signal result or refresh error, and on Services "Refreshing…" or a
  refresh error, now appear after it instead of replacing it.
- A timed-out `systemctl` that had spawned helper processes could keep its
  output pipes open and delay collector shutdown; the whole process group is
  now killed.

### Internal

- `src/app.rs` split into per-screen modules; modals tracked as a single
  overlay; global tab keys shared; key-binding, README and Esc-order tests;
  shared counter-rate helper.

## [0.2.2] - 2026-09-22

Collector lifecycle and narrow-layout release. No new keys or screens.

### Changed

- `journalctl` starts on the first visit to the Logs tab instead of at
  startup.
- Services are collected only while the Services tab is visible; opening the
  tab requests one immediate refresh. A hidden, paused collector is not
  reported as stale.
- All background collectors share one stop/pause/refresh control primitive.

### Fixed

- Overview no longer drops logical CPUs without an overflow line, no longer
  shows fewer CPUs in a taller terminal, and no longer renders RAM, GPU,
  storage, or network as a heading without content at narrow widths.
- Dense CPU cells keep a space between the label and the value.
- Tab labels no longer run together at 40 columns; narrow terminals use short
  labels (`Ovr Proc Svc Logs Net`) with matching mouse targets.

## [0.2.1] - 2026-09-22

Reliability and efficiency release. No new keys or screens.

### Added

- A `stale` marker in the frame title when the metrics, process, network, or
  services collector behind the current screen stops delivering data.
- `rust-version = "1.88"` in `Cargo.toml` (the minimum supported Rust version
  for the locked dependencies).

### Changed

- The main loop applies all ready updates before rendering, so snapshots that
  arrive together cost one redraw. Background data redraws at most every
  50 ms; keyboard, mouse, and resize still redraw immediately.
- Process command lines are cached per `(PID, start_time)` instead of being
  re-read from `/proc` every second.
- Process sort and search keys are lowercased once per snapshot, and hidden
  Processes snapshots defer filtering and sorting until the tab is shown.

### Fixed

- A hung `systemctl` can no longer stall the Services tab or block exit. The
  listing is bounded by a 10 s timeout and reports `systemctl timed out`.
- The Logs `PRIORITY` header is no longer truncated.
- The Overview root filesystem row no longer draws its label over the gauge.
- Interfaces reporting an `unknown` state (such as `lo`) are shown neutrally
  as `◌ unknown` instead of an uppercase warning.

## [0.2.0] - 2026-09-17

### Added

- Redesigned Overview with side-by-side or stacked System and Hardware
  panels: CPU history, load averages, per-CPU grid, RAM usage, and hardware
  inventory (CPU model, RAM modules, GPUs, NVMe/SATA storage).
- Compact network interface summary with live RX/TX rates on Overview.
- Aggregate CPU and RAM summary on the Processes screen.
- Minimum terminal size (40x15) with an explicit warning below it.

### Changed

- Collector communication is bounded and snapshot-based.
- Journal ingestion is bounded and scheduled so sustained log traffic cannot
  starve terminal input, quit, or resize handling.
- Search filtering is scoped to the active tab.

### Fixed

- Process signals are delivered through pidfds after identity revalidation,
  closing PID-reuse races; signaling fails closed when pidfds are unavailable.
- Resize handling and terminal teardown ordering were hardened.
- Network rates reset safely after `/proc/net/dev` read failures.

## [0.1.0] - 2026-09-11

- Initial release with Overview, Processes, Services, Logs, and Network screens.

[Unreleased]: https://github.com/Seqat/tuxctl/compare/v0.3.5...HEAD
[0.3.5]: https://github.com/Seqat/tuxctl/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/Seqat/tuxctl/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/Seqat/tuxctl/compare/v0.3.0...v0.3.3
[0.3.0]: https://github.com/Seqat/tuxctl/compare/v0.2.7...v0.3.0
[0.2.7]: https://github.com/Seqat/tuxctl/compare/v0.2.5...v0.2.7
[0.2.5]: https://github.com/Seqat/tuxctl/compare/v0.2.2...v0.2.5
[0.2.2]: https://github.com/Seqat/tuxctl/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Seqat/tuxctl/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Seqat/tuxctl/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Seqat/tuxctl/releases/tag/v0.1.0
