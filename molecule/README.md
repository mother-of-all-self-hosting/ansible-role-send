<!--
SPDX-FileCopyrightText: 2018-2025 Slavi Pantaleev
SPDX-FileCopyrightText: 2019-2022 Aaron Raimist
SPDX-FileCopyrightText: 2019-2023 MDAD project contributors
SPDX-FileCopyrightText: 2023 QEDeD
SPDX-FileCopyrightText: 2024 Fabio Bonelli
SPDX-FileCopyrightText: 2024 Nikita Chernyi
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Molecule Testing

This role supports [Molecule](https://docs.ansible.com/projects/molecule/), an Ansible testing framework designed for developing and testing Ansible collections, playbooks, and roles.

## Prerequisites

To utilize Molecule you need to prepare several requirements:

- **x86** computer running one of these operating systems that make use of [systemd](https://systemd.io/):
  - **Archlinux**
  - **CentOS**, **Rocky Linux**, **AlmaLinux**, or possibly other RHEL alternatives (although your mileage may vary)
  - **Debian** (10/Buster or newer)
  - **Ubuntu** (18.04 or newer, although [20.04 may be problematic](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/ansible.md#supported-ansible-versions) if you run the Ansible playbook on it)
- `root` access on the computer which Molecule runs against
- [Ansible](http://ansible.com/) program
- [Python](https://www.python.org/)
  - Most distributions install Python by default, but some don't (e.g. Ubuntu 18.04) and require manual installation (something like `apt-get install python3`)
- [Docker](https://www.docker.com)
  - Access to Docker UNIX socket (`/var/run/docker.sock`) is required by default

## Installation

To set up the environment for using Molecule, run the command below on the terminal:

```bash
python3 -m venv ./molecule/venv
source ./molecule/venv/bin/activate
pip3 install -r ./molecule/requirements.txt
```

## Scenarios

Currently these testing scenarios are available:

### `default`

Tests a standard Send installation against a Valkey data-store.

### `default-selfbuild`

Tests the same installation, but with the container image built locally from Send's own repository instead of pulled from the registry.

Because self-building only changes what is tested when `send_version` changes, CI runs this scenario on branches carrying a version bump and on manual dispatch, rather than on every push.

### `default-stale-container`

Tests that Send is still considered to need a restart when its configuration changed, but the service was not restarted afterwards (e.g. because a previous run failed midway).

## What the scenarios assert

Serving a page is not evidence that Send works: it answers `200` on `/`, `/config`, `/__version__` and `/__lbheartbeat__` even with its metadata store completely unreachable. The scenarios therefore assert that:

- the running process reports the version `send_version` pins, and runs the container image the role configures (or, for `default-selfbuild`, the locally built one, from a checkout standing at that same revision);
- `/config` reports the limits and dropdown defaults that the role's `env` file rendered, using values Send would never arrive at on its own;
- `/__heartbeat__` answers `200`, which is the only endpoint that pings Redis and the storage backend;
- a real upload over Send's WebSocket API lands its metadata in Valkey and its blob under the role's own data path, and `/api/exists` resolves that upload while rejecting an identifier that was never uploaded.

The upload is performed by [`files/send_upload_probe.py`](./files/send_upload_probe.py). Send's browser client encrypts what it uploads, but the server treats the payload as opaque bytes, so an unencrypted upload exercises the same server-side path without needing the browser's key exchange.

## Running

By default it is configured to run the scenarios on Ubuntu 26.04.

```bash
molecule test --scenario-name default
```

You can utilize other distributions by setting one to the `MOLECULE_DISTRO` environment variable:

```bash
# Ubuntu 24.04
MOLECULE_DISTRO=ubuntu2404 molecule test --scenario-name default

# Debian 13
MOLECULE_DISTRO=debian13 molecule test --scenario-name default

# Debian 12
MOLECULE_DISTRO=debian12 molecule test --scenario-name default
```
