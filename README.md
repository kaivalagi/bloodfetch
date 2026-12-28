# bloodfetch

A [Blood](https://github.com/anomalyco/blood)-based system information tool inspired by
[fastfetch](https://github.com/fastfetch-cli/fastfetch): fastfetch-style CLI, module names,
and two-column ASCII-logo + key/value output, written in `.blood` for Linux.

> **Status:** v1 implemented. `blood check`, `blood lint`, `blood test` (14 tests), and
> `blood build bloodfetch.main -o bloodfetch` all pass. See [AGENTS.md](AGENTS.md) for
> architecture, conventions, and extension notes.

## Goals

- Familiar fastfetch UX: default output looks like `fastfetch --logo none` plus a logo,
  with `Key: value` pairs, colored keys, and an ANSI color block footer.
- Same module vocabulary (`os`, `kernel`, `uptime`, `cpu`, `gpu`, `memory`, `swap`, `disk`,
  `packages`, `shell`, `terminal`, `localip`, `locale`, `colors`, ...) so muscle memory carries over.
- Machine-readable `--format json` for selected modules (`-s os:cpu:memory --format json`).
- Simple TOML configuration and CLI flags (no JSONC requirement).

## Non-goals (v1)

- Full parity with fastfetch's ~90 modules, image/sixel logos, macOS/Windows support,
  JSONC configs, or FFI-based hardware sensors. The registry is designed so these can be
  added incrementally.

## Planned usage

```sh
bloodfetch                                  # default config + built-in logo
bloodfetch --logo none                      # plain key/value output
bloodfetch -s os:kernel:cpu:memory           # select modules
bloodfetch -s os:cpu --format json           # JSON output (fastfetch-compatible shape)
bloodfetch -c ./bloodfetch.toml              # custom TOML config
bloodfetch --gen-config                     # write a default TOML config
bloodfetch --color never --pipe false        # force color, ignore piped stdout
```

### Planned flags

| Flag | Meaning |
|---|---|
| `-c`, `--config PATH` | Load TOML config file |
| `-s`, `--show-modules LIST` | Colon/comma-separated modules to display (overrides config) |
| `--format default\|json` | Human-readable layout or JSON module data |
| `--pipe auto\|true\|false` | Pipe-aware color/layout behavior (default `auto`) |
| `--color auto\|always\|never` | ANSI color mode (default `auto`) |
| `-l`, `--logo auto\|none\|NAME\|PATH` | Logo selection |
| `--gen-config [PATH]` | Generate a starter TOML configuration |
| `-v`, `--version` / `-h`, `--help` | Version and usage |

### Example TOML config

```toml
modules = ["title", "separator", "os", "host", "kernel", "uptime", "packages",
           "shell", "terminal", "cpu", "gpu", "memory", "swap", "disk",
           "localip", "locale", "break", "colors"]

[display]
pipe = "auto"
color = "auto"
separator = "-------------"
show_errors = false
gap = 2

[logo]
type = "auto"   # auto | none | ascii | file
source = ""     # logo name or file path when type is ascii/file
```

## Planned modules

| Group | Modules | Primary sources |
|---|---|---|
| System | `title`, `os`, `host`, `kernel`, `uptime`, `loadavg`, `processes`, `locale`, `datetime` | `/etc/os-release`, `/proc`, `/sys/class/dmi/id`, env |
| Hardware | `cpu`, `gpu`, `memory`, `swap`, `disk` | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/mounts`, `df`, `lspci` |
| Software | `shell`, `packages`, `terminal`, `editor`, `custom`, `command` | env, package managers, host commands |
| Network | `localip`, `dns` | `ip`/`/proc/net`, `/etc/resolv.conf` |
| Decor | `separator`, `break`, `colors` | built-in |

## Build & test (once implemented)

Requires Blood 0.0.19+ and Clang 16+ (`BLOOD_CC` if clang is not on `PATH`).

```sh
blood test                                   # inner loop
blood check && blood lint                    # finish gate
blood build bloodfetch.main -o bloodfetch    # native binary
./bloodfetch --logo none
```

Parity reference on this host: `fastfetch --logo none`.

## Layout

```
AGENTS.md          agent continuity, Blood conventions, implementation checklist
README.md          this file
package.blood      manifest (added during implementation)
cli.blood          @derive(cli.Command) options
config.blood       @derive(config.Config) TOML schema + defaults
module.blood       Field / ModuleResult + registry
format.blood       pure unit formatters
logo.blood         built-in ASCII logos and file loading
render.blood       layout, ANSI color, JSON output
main.blood         program entry
modules/           system.blood, hardware.blood, software.blood, network.blood, decor.blood
*_tests.blood      sibling tests
```

## License / attribution

Original Blood code in this repository. The design is inspired by fastfetch (MIT); no
fastfetch source is vendored. If upstream logos or presets are imported later, keep their
MIT license notice and attribution here.
