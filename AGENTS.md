# AGENTS.md — bloodfetch

Instructions for AI agents working in this workspace. Read this file before making changes.

## What this project is

`bloodfetch` is a Blood (`0.0.19`) implementation of a fastfetch-style system information
tool, inspired by https://github.com/fastfetch-cli/fastfetch (MIT).

Scope decisions confirmed with the user on 2026-12-28:

- **Core-compatible subset**, not full fastfetch parity: ~15–20 Linux modules with
  fastfetch-compatible module names, keys, and visual layout; extensible registry for more.
- **Linux only**: collect from `/proc`, `/sys`, `/etc`, environment, and host commands.
  No macOS/Windows backends, no C FFI in v1.
- **Simpler config**: TOML + CLI flags via `pkg/config` (not fastfetch JSONC parity).
- **Output**: default aligned logo + `Key: value` rendering, `--format json`,
  `--pipe` and `--color` controls.

## Current status

**Implemented (v1).** `package.blood`, all `.blood` sources, and the `bloodfetch` binary
exist. `blood check`, `blood lint`, `blood test` (14 tests), and
`blood build bloodfetch.main -o bloodfetch` all pass. Parity checked against
`fastfetch --logo none` on NixOS x86_64.

Notes for future sessions:
- Config uses a comma/colon-separated `modules` *string* (not a TOML array) because
  `pkg/config` flattens arrays into `modules.0`, `modules.1`, ...; `bloodfetch.format.module_list`
  splits on `:` and `,`.
- Module keys are printed unpadded (`Key: value`) to match fastfetch; the logo column is
  padded to the widest logo line plus `display.gap`.
- `host` is skipped when DMI reports a placeholder (`System Product Name`, etc.).
- `disk` deduplicates by source device and hides `/boot`, `/efi` to match fastfetch defaults.
- `colorize` maps `${1}`..`${9}` to ANSI 30..38 unless `logo.colors` overrides.
- `clang` is not on default `PATH`; set `BLOOD_CC` to a Clang 16+ wrapper.

## Environment

- `blood` 0.0.19 at `/home/mark/.nix-profile/bin/blood`; bundled skill docs at
  `/home/mark/.nix-profile/libexec/blood/share/skill/` (`SKILL.md`,
  `references/{language,errors,traps}.md`, `examples/`). Read them if unsure about syntax.
- Clang 16+ is required for `blood build`; `clang` is not on default `PATH` on this host
  (Clang 21 exists in `/nix/store`). Set `BLOOD_CC` to a Clang 16+ binary if `build` complains.
- Host for parity checks: NixOS x86_64 with `fastfetch` 2.72.0 installed. Compare with
  `fastfetch --logo none` and `bloodfetch --logo none`.
- Blood stores definitions in `.blood/store` (auto-synced on the default branch unless
  `--frozen`); treat it as compiler state, not hand-edited source.

## Blood workflow (authoritative)

- **Inner loop:** edit `.blood` files, then `blood test` (skip `check`/`lint` while iterating).
- **Finish gate (once at end):** `blood check` + `blood lint` + `blood build bloodfetch.main -o bloodfetch`.
- Start a new project with `blood new` only if scaffolding from scratch; file edits are
  auto-synced into the store.

## Blood rules that matter here

- No imports: `namespace` is dotted and applies to the end of the file; refer to other
  files by qualified path (e.g. `bloodfetch.format.bytes`).
- Mark exported items and struct fields `pub`, and package-local helpers `priv`.
- `let` is mutable by default (never `let mut`). Parameters are read borrows unless
  declared `mut`/`move`; call sites write `f(mut x)` / `f(move x)` (dot calls supply `mut`).
- `@derive(Copy)` / `@derive(Copy, Eq)` for bitwise-copy value types; no `Clone` derive
  (`.clone()` is structural), no `as` casts (`.to_u64()` etc.), no `+` on `str`
  (interpolation `"$k: $v"`, `std.text.join`, `std.bytes.Bytes.push_str`).
- External world = services in `needs { ... }`; wire them in `main` or tests via
  `provide { ... }`. Use narrow services (`std.sys.Fs`, `std.sys.Env`, `std.sys.Process`,
  `std.sys.Clock`, `std.sys.Stdio`, `std.sys.Tty`) rather than `std.os.Libc` where possible.
- Declare every propagated error in `fails { ... }` and handle with `try`/`catch`, `?`,
  or `??`. Catch per-module failures so one broken probe renders an error line instead
  of aborting the whole program.
- Closures are second-class: pass literals directly as call arguments; never store them
  in locals or struct fields. Use an explicit module registry function, not a
  `Vec<fn ...>` table, for `collect`.
- Avoid silent-clone APIs: prefer `Map.get_view`, `Vec.get_view`, `Vec.append_move`,
  `m.for_each` over cloning variants (see `references/traps.md`).
- `std.json` parses strict RFC 8259 only (no comments, no trailing commas). TOML via
  `pkg/config` is the config format; `--format json` uses `@derive(std.Json)` and
  `std.json.encode_pretty_into`.
- One statement per line, `//` or `///` comments only (no `/* */`), empty block `{}`.
- CLI parsing via `@derive(cli.Command)` + `cli.run_as<T>(name, version) { opts => ... }`
  (see bundled `examples/cli/main.blood`); config via `@derive(config.Config)` +
  `config.Loader.with_toml_file(...).with_defaults(...).decode<Config>()`.

## Planned file layout

| File | Responsibility |
|---|---|
| `package.blood` | `Package { name: "bloodfetch", entry: "bloodfetch.main" }`, `Dep { name: "config", source: .Blood, caps: [.Fs, .Env] }` |
| `cli.blood` | `@derive(cli.Command)` options: `-c/--config`, `-s/--show-modules`, `--format`, `--pipe`, `--color`, `-l/--logo`, `--gen-config`, `-v/--version`, `-h/--help` |
| `config.blood` | `@derive(config.Config)` schema + defaults: `modules` (comma/colon-separated string), `[display]`, `[logo]`, `[custom]`, `[command]`, `STARTER` TOML |
| `module.blood` | `Field`, `ModuleResult`, `pub fn collect(name, cfg) -> Option<ModuleResult>` registry |
| `format.blood` | Pure formatters: `bytes` (`11.49 GiB`), `hz` (`4.98 GHz`), `uptime`, `percent` |
| `logo.blood` | Built-in ASCII logos, `none`, `-l <path>` loading, color placeholders |
| `render.blood` | Two-column logo + key/value layout, ANSI key tinting, `--format json` |
| `main.blood` | Entry point: CLI → config → collect → render → `Stdio.write_out_or_broken_pipe` |
| `modules/system.blood` | `title`, `os`, `host`, `kernel`, `uptime`, `loadavg`, `processes`, `locale`, `datetime` |
| `modules/hardware.blood` | `cpu`, `gpu`, `memory`, `swap`, `disk` |
| `modules/software.blood` | `shell`, `packages`, `terminal`, `editor`, `custom`, `command` |
| `modules/network.blood` | `localip`, `dns` |
| `modules/decor.blood` | `separator`, `break`, `colors` |
| `*_tests.blood` | Sibling test files (sibling `foo_tests.blood` beside `foo.blood`) |

## Data sources (Linux, no FFI)

- `os`: `/etc/os-release` (`PRETTY_NAME`, `NAME`, `VERSION_ID`, `VERSION_CODENAME`)
- `kernel`: `/proc/sys/kernel/osrelease`
- `uptime`: `/proc/uptime`
- `loadavg`: `/proc/loadavg`
- `processes`: count numeric directories in `/proc` via `std.sys.Fs.list`
- `host`: `/sys/class/dmi/id/product_name` (often absent in VMs/containers → error/skip)
- `cpu`: `/proc/cpuinfo` (`model name`, `cpu cores`, `cpu MHz`)
- `memory` / `swap`: `/proc/meminfo` (`MemTotal`, `MemAvailable`, `SwapTotal`, `SwapFree`)
- `disk`: `/proc/mounts` + `df -B1 --output=...` via `std.sys.Process.run_status`
- `gpu`: `lspci` or `/sys/class/drm/card*/device/` via `std.sys.Process`/`Fs`
- `shell`, `terminal`, `editor`: `std.sys.Env` (`SHELL`, `TERM`, `TERM_PROGRAM`, `VISUAL`, `EDITOR`)
- `packages`: detect `nix-env`, `dpkg-query`, `rpm`, `pacman` via `std.sys.Process`
- `localip`: `ip -4 -o addr` or `/proc/net/fib_trie`; `dns`: `/etc/resolv.conf`
- `datetime`: `std.sys.Clock.wall` + `std.time` formatting
- `colors`: ANSI 16-color block footer, gated by color mode

## Implementation checklist

1. Scaffold `package.blood`, `cli.blood`, `config.blood`, `module.blood`, `format.blood`,
   `logo.blood`, `render.blood`, `main.blood`; decor + `title`/`os`/`kernel`/`uptime`.
   Run `blood test`, `blood check`, `blood build`, execute binary.
2. `/proc` + `/sys` modules: `cpu`, `memory`, `swap`, `disk`, `loadavg`, `processes`,
   `host`, `locale`, `dns`, `localip`.
3. Command-backed modules: `gpu`, `shell`, `packages`, `terminal`, `editor`, `colors`,
   `custom`, `command`; finish `--format json`, `--gen-config`, pipe/color handling.
4. Unit tests for pure formatters, config defaults, CLI parsing, and rendering;
   finish gate `blood check` + `blood lint` + `blood build`; compare against
   `fastfetch --logo none`.

## Out of scope for v1

JSONC configs, fastfetch's ~90 modules, image/sixel/kitty logos, macOS/Windows
backends, FFI-heavy hardware sensors/DRM/Wayland queries, network-dependent modules
(public IP, weather).

## References

- Bundled Blood skill: `/home/mark/.nix-profile/libexec/blood/share/skill/SKILL.md`
- Blood language/traps: `references/language.md`, `references/traps.md`, `references/errors.md`
- Offline guides: `blood guide packages`, `blood guide testing`, `blood guide style`, `blood guide ffi`
- Upstream: https://github.com/fastfetch-cli/fastfetch
