# Home Assistant App: Gitea Runner

## How to Use

### 1. Generate a Runner Registration Token in Gitea

1. Open your Gitea instance (global, organization, or repository scope):
   - **Global (instance-wide)**: **Site Administration** &rarr; **Actions** &rarr; **Runners** &rarr; **Create new runner**
   - **Organization**: Organization **Settings** &rarr; **Actions** &rarr; **Runners** &rarr; **Create new runner**
   - **Repository**: Repository **Settings** &rarr; **Actions** &rarr; **Runners** &rarr; **Create new runner**
2. Copy the generated registration token.

### 2. Configure the App

1. Open the **Configuration** tab of the **Gitea Runner** app in Home Assistant.
2. Set `instance_url` to your Gitea URL (e.g., `https://gitea.example.com` or `http://homeassistant.local:3000`).
3. Paste the token into `registration_token` and choose a `runner_name`.
4. Choose your execution mode (`docker_mode`), then **Save** and **Start** the app.

> [!NOTE]
> Once registered, the runner credentials are stored persistently in `/data/.runner`. You may clear `registration_token` afterwards if you prefer; it is only needed again if you change `instance_url`.

---

## Execution Modes (`docker_mode`)

### `dind` — Embedded Docker-in-Docker (Default)

Runs an isolated `dockerd` daemon inside this app (with its data stored in `/data/docker` and a dedicated `10.89.0.0/16` subnet pool), keeping workflow containers, images, and networks completely separate from Home Assistant's Docker daemon.

1. In the **Gitea Runner** app **Info** tab, **disable Protection Mode** (required for `CAP_SYS_ADMIN` / `CAP_NET_ADMIN` needed by the nested `dockerd`).
2. Keep `docker_mode: dind` and customize Docker-based `labels` if desired (default: `ubuntu-latest`, `ubuntu-24.04`, `ubuntu-22.04`).
3. By default, the inner Docker socket is **not** mounted into job containers (`allow_job_docker: false`). Enable `allow_job_docker: true` only if your workflows need to run `docker build` / `docker compose` inside the isolated DinD daemon.

### `external` — Remote Docker Daemon (Protection Mode Compatible)

Runs containerized workflows against an external Docker host without disabling Home Assistant Protection Mode:

1. Keep **Protection Mode enabled**.
2. Set `docker_mode: external` and `docker_host` (e.g., `tcp://192.168.1.50:2375`).

### `disabled` — Host Mode Only (No Docker, Protection Mode Compatible)

Executes jobs directly inside the `gitea-runner` container (`bash`, `git`, `nodejs`, `curl`, `openssh-client` pre-installed) with **Protection Mode enabled**:

1. Keep **Protection Mode enabled**.
2. Set `docker_mode: disabled` and configure `:host` labels:
   ```yaml
   labels:
     - "linux-host:host"
   ```
3. Target `runs-on: linux-host` in your workflow YAML.

---

## Configuration Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `instance_url` | url | `http://homeassistant.local:3000` | URL of your Gitea instance. |
| `registration_token` | password | `""` | Registration token from Gitea (required on initial setup, when changing `instance_url`, or when `force_reregister` is enabled). |
| `force_reregister` | boolean | `false` | Delete `/data/.runner` and re-register on startup using `registration_token` (automatically resets back to `false` once registration succeeds). |
| `runner_name` | string | `homeassistant-runner` | Runner name shown in Gitea. |
| `labels` | list(string) | `ubuntu-latest`, `ubuntu-24.04`, `ubuntu-22.04` (`docker://...`) | List of `label:executor` mappings (`docker://...` or `host`). |
| `capacity` | integer | `1` | Maximum concurrent workflow jobs (1–32). |
| `log_level` | string | `info` | Runner log verbosity (`trace`, `debug`, `info`, `warn`, `error`). |
| `insecure` | boolean | `false` | Skip TLS certificate verification when connecting to Gitea. |
| `ca_file` | string | optional | Custom PEM CA certificate file in `/ssl/` (or absolute path) to trust a private CA. |
| `cache_enabled` | boolean | `true` | Enable built-in `actions/cache` server storing cache data in `/data/cache`. |
| `cache_host` | string | optional | Hostname or IP job containers use to reach the cache server (auto-detected if omitted). |
| `cache_port` | port | optional | Fixed port for the built-in cache server (random free port if omitted). |
| `docker_mode` | string | `dind` | Execution mode: `dind` (embedded isolated Docker daemon), `external` (remote `docker_host`), or `disabled` (host-mode `:host` jobs only). |
| `docker_host` | string | `""` | Remote Docker daemon address when `docker_mode` is `external` (e.g. `tcp://docker.local:2375`). |
| `allow_job_docker` | boolean | `false` | In `dind` mode, expose the inner Docker socket to job containers (enables `docker build` inside jobs and automatic post-job `sweep`). |
| `docker_prune_on_start` | boolean | `true` | In `dind` mode, prune stopped containers, dangling images, and unused networks on startup. |
| `min_free_disk_space_mb` | integer | `2048` | Pause accepting new jobs if free disk space drops below this MiB threshold (`0` disables the check). |
| `dind_subnet` | string | optional (`10.89.0.0/16`) | CIDR address pool for the internal DinD daemon (`10.89.0.0/16` by default to avoid Home Assistant subnet collisions). |
| `docker_network` | string | `""` | Docker network for job containers (`host`, `bridge`, custom name, or `""` for per-job networks). |
| `docker_privileged` | boolean | `false` | Launch job containers in privileged mode. |
| `docker_force_pull` | boolean | `false` | Always pull Docker job images even if cached locally. |
| `docker_options` | string | `""` | Extra options passed to job containers (e.g. `--add-host=gitea.local:host-gateway`). |
| `valid_volumes` | list(string) | `[]` | Allowed bind-mount/volume globs for job containers (empty allows none; `**` allows any). |
| `env_vars` | list(string) | `[]` | Extra `KEY=VALUE` environment variables injected into every job. |

## Backups & Storage

Runner registration credentials (`/data/.runner`) and generated configuration (`/data/config.yaml`) are included in Home Assistant backups. Large ephemeral/rebuildable directories (`/data/docker`, `/data/work`, and `/data/cache`) are automatically excluded via `backup_exclude` so Home Assistant backups stay small.
