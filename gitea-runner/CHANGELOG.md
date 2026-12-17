<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->

## 0.3.0

- Update Gitea Runner to 6.2.1

## 0.2.1

- Update `nodejs` to 24.24.0-r0

## 0.2.0

- Update Gitea Runner to 6.2.0

## 0.1.1

- Remount `/proc/sys` read-write for embedded DinD so container networking can configure `net.ipv6.conf.eth0.disable_ipv6`
- Add `force_reregister` option to re-register the runner with a new scope/token (automatically resets back to `false` after successful registration)
- Remove default Docker capabilities (`AUDIT_WRITE`, `MKNOD`, `SETFCAP`) from `privileged` list to satisfy Home Assistant app linter

## 0.1.0

- Initial release with Gitea Runner 6.1.0
- Embedded Docker-in-Docker (`docker_mode: dind`) isolated from Home Assistant's Docker daemon, with automatic `overlay2` / `fuse-overlayfs` / `vfs` storage detection and non-overlapping `10.89.0.0/16` subnet pool
- Optional `external` (remote `docker_host`) and `disabled` (host-mode `:host`) execution modes compatible with Protection Mode
- Automatic backup exclusion for `/data/docker`, `/data/work`, and `/data/cache`, low-disk job pause guard, and optional startup pruning
- Automatic runner registration and persistent state under `/data/.runner`
