# Home Assistant App: Gitea Runner

Gitea Actions runner app for Home Assistant to execute CI/CD workflows from your Gitea instance.

[![GitHub Release][releases-shield]][releases]
![Project Stage][project-stage-shield]

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Project Maintenance][maintenance-shield]
[![GitHub Activity][commits-shield]][commits]

## About

This app runs the official [Gitea Runner](https://gitea.com/gitea/runner) (`gitea-runner`) inside Home Assistant with an isolated embedded Docker-in-Docker daemon so CI/CD job containers never touch Home Assistant's own Docker daemon.

## Features

- Runs official `gitea-runner` (verified with SHA-256 checksums)
- Isolated embedded Docker-in-Docker (`docker_mode: dind`) keeping workflow containers, images, and networks completely separate from Home Assistant
- Inner Docker socket hidden from job containers by default (`allow_job_docker: false`)
- Optional `external` remote Docker daemon and `disabled` host-mode (`:host`) execution modes (compatible with Protection Mode)
- Excludes Docker layers, caches, and workspaces from Home Assistant backups (`backup_exclude`), with low-disk admission guard and startup pruning
- Automatic registration and persistent runner identity in `/data/.runner`
- Built-in Actions cache server (`/data/cache`) and custom CA certificate support via `/ssl/`

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[commits-shield]: https://img.shields.io/github/commit-activity/y/jmichelp/ha-app-gitea.svg
[commits]: https://github.com/jmichelp/ha-app-gitea/commits/main
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[project-stage-shield]: https://img.shields.io/badge/project%20stage-experimental-yellow.svg
[releases-shield]: https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fjmichelp%2Fha-app-gitea%2Fmain%2Fgitea-runner%2Fconfig.yaml&query=%24.version&prefix=v&label=release
[releases]: https://github.com/jmichelp/ha-app-gitea/releases
