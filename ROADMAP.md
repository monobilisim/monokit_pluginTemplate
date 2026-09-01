# <plugin> Roadmap

Template roadmap. Copied along with the rest of pluginTemplate when a new
plugin repo is created — replace `<plugin>` and the monokit1 reference, then
fill in the checklists.

Conventions used across the plugin roadmaps:

- `[X]` done, `[ ]` not started, `[-]` partially done, `[~]` deliberately
  out of scope here (say where it lives instead).
- Sub-bullets carry the detail that is easy to lose: the alarm keys, the
  thresholds, the failure modes that must stay distinguishable.
- Anything blocked on monokit_lib or the base says so, and links to
  [../../lib/ROADMAP.md](../../lib/ROADMAP.md) or
  [../../ROADMAP.md](../../ROADMAP.md).

## Scaffolding

- [X] Plugin skeleton from pluginTemplate (go.mod, justfile, Containerfile, test harness)
- [ ] Example config `config/<name>.yml`
- [ ] Config struct + `<name>.yml` case wired into monokit_lib
- [ ] Typed state tables (no key/value tables — explicit tables per plugin)
- [ ] Containerfile: test fixture for the service under check
- [ ] Podman integration tests
- [ ] Register in the root repo (`.gitmodules`, `go.work`, makefile `ACTIVE_PLUGINS`, README module list)
- [ ] Auto-detection: require the config file **and** evidence the service is
      installed, so deleting the config disables the plugin

## Features

- [ ] One entry per monokit1 check, with its alarm key and threshold
- [ ] Recovery behaviour for each check (what clears the alarm, what closes the issue)
- [ ] Redmine issue create/update/close where monokit1 raised one

## Cross-cutting

- [ ] Health summary box output, compact and full (depends on the lib renderer)
- [ ] Health data POST to the server API (depends on base client/server API)
- [ ] Version reporting (usually osHealth's vlib, not this plugin — link to it)
