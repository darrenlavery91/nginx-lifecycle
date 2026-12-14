# nginx

**Install**, **upgrade/downgrade** and **uninstall** nginx on Linux and Windows from one role, driven by a single
variable (`nginx_action`). Every action has a dry run, the config is backed up before anything changes, and
Windows upgrades roll back automatically if the new version does not come up.

| Platform | How nginx is installed | Service |
|---|---|---|
| Rocky Linux / RHEL 9 | official nginx.org **stable** repo, exact package version | systemd |
| Ubuntu LTS (jammy, noble) | official nginx.org repo, exact package version | systemd |
| Windows Server 2019 / 2022 / 2025 | official nginx.org zip unpacked to `C:\nginx-<version>` | NSSM service `nginx` |

Collections: `ansible.windows` for Windows targets (`ansible-galaxy collection install -r requirements.yml`).
Linux targets need nothing beyond ansible-core 2.15+.

## Install the role

```sh
ansible-galaxy role install darrenlavery91.nginx
# or straight from GitHub (requirements.yml):
#   roles:
#     - name: nginx
#       src: https://github.com/darrenlavery91/nginx_role.git
#       scm: git
ansible-galaxy collection install ansible.windows     # only needed for Windows hosts
```

## What a run does

| Action | Rocky/RHEL 9 + Ubuntu | Windows |
|---|---|---|
| **install** | same version already installed: nothing to do (service enabled + started); a different version: refuse (use upgrade) -> add nginx.org repo (signing key checked by dnf/apt) -> download the pinned package -> install -> `nginx -t` -> enable + start -> verify the version | service already runs `C:\nginx-<version>\nginx.exe`: nothing to do (service started); a different install: refuse (use upgrade) -> download (or use a manually supplied) zip -> unpack to `C:\nginx-<version>` -> fetch NSSM if missing -> `nssm install` + AppDirectory / `-p "<dir>"` / auto start / log files -> `nginx -t -p` -> start -> verify. **The service is removed again if any step fails** |
| **upgrade** / downgrade | back up `/etc/nginx` -> download the target package -> install the exact version in either direction (`allow_downgrade`) -> `nginx -t` -> restart (only if the package changed) -> verify | read the current folder from the NSSM registry keys -> stage `C:\nginx-<new>` beside the old one -> copy `conf` + `html` -> zip the old `conf` -> `nginx -t` with the **new** binary -> stop -> NSSM to the new exe / folder / `-p` -> start -> verify version + service state. **Any failure: NSSM pointed back at the old folder and the service restarted on the old binary** |
| **uninstall** | back up `/etc/nginx` -> stop + disable -> remove the package -> with `nginx_uninstall_purge: true` also delete config, logs, cache, content -> optional repo removal | zip `conf` -> stop -> delete the service -> with `nginx_uninstall_purge: true` delete the install folder |

`dry_run: true` works for every action: install/upgrade stop after download, stage, backup and config test (no
package installed, no service change, no restart); uninstall only backs up and reports what it would remove.

Real uninstalls need `nginx_confirm_uninstall: true`; without it the role stops before doing anything.

Re-running install converges: hosts already on the requested version are reported and skipped, so one
install playbook can run across a mixed fleet. A host on a *different* version is never overwritten by install.

## Usage

```sh
ansible-playbook -i inventory.ini examples/install.yml   -e dry_run=true   # preview
ansible-playbook -i inventory.ini examples/install.yml
ansible-playbook -i inventory.ini examples/upgrade.yml   -e nginx_version=1.30.9
ansible-playbook -i inventory.ini examples/downgrade.yml -e nginx_version=1.28.3
ansible-playbook -i inventory.ini examples/uninstall.yml                    # keeps config/content
ansible-playbook -i inventory.ini examples/uninstall.yml -e nginx_uninstall_purge=true
ansible-playbook -i inventory.ini examples/check_config.yml                 # read-only nginx -t
```

| Example | What it shows |
|---|---|
| `examples/inventory.ini` | Linux + Windows groups, WinRM and Win32-OpenSSH settings |
| `examples/install.yml` | fresh install, optional install root / NSSM mirror / checksum |
| `examples/upgrade.yml` | upgrade with automatic rollback on Windows |
| `examples/downgrade.yml` | move to an older version (also the way to go back after an upgrade) |
| `examples/uninstall.yml` | uninstall with or without purge |
| `examples/offline_install.yml` | Windows install from manually downloaded files |
| `examples/check_config.yml` | read-only config test and version on both platforms |

Minimal play:

```yaml
- hosts: nginx
  gather_facts: true          # required: the role picks the platform from facts
  serial: 1
  roles:
    - role: nginx
      vars:
        nginx_action: upgrade
        nginx_version: "1.30.9"   # quoted!
```

## Windows: offline / manual downloads

If nginx.org or nssm.cc can't be reached (proxy, air gap, nssm.cc returning 503s), download the files yourself,
copy them onto the Windows host and turn the downloads off:

| Switch | What the role expects instead of downloading |
|---|---|
| `ignore_nginx_download: true` | the nginx zip at `nginx_win_nginx_zip` (default `C:\Windows\Temp\nginx-<version>.zip`), **or** an already extracted `C:\nginx-<version>\nginx.exe` |
| `ignore_nssm_download: true` | `nssm.exe` at `nginx_win_nssm_exe` (default `C:\nssm\nssm.exe`), **or** the NSSM release zip at `nginx_win_nssm_zip` (default `C:\Windows\Temp\nssm.zip`); the right 32/64-bit exe is taken from it |

Paths are on the **Windows host** (not the controller) and may contain spaces. A missing file stops the run before
anything changes, with a message saying where the role looked. If `nginx_win_download_checksum` is set, a manually
supplied zip is checked against it before extraction. See `examples/offline_install.yml`.

On the command line always write `=true` (`-e ignore_nginx_download=true`): Ansible **silently ignores** a bare
`-e ignore_nginx_download`. Pass Windows paths in a vars file (`-e @offline.yml`) rather than `-e key=value`, which
turns `C:\nginx` into `C:` + newline + `ginx`.

## Variables

| Variable | Default | Notes |
|---|---|---|
| `nginx_action` | *(required)* | `install`, `upgrade` (also downgrades) or `uninstall` |
| `nginx_version` | `"1.30.9"` | exact version to install / move to; keep it quoted |
| `dry_run` / `nginx_dry_run` | `false` | prepare, back up and report; never switch the running service |
| `nginx_service_name` | `nginx` | systemd unit / NSSM service name |
| `nginx_confirm_uninstall` | `false` | must be `true` for a real uninstall |
| `nginx_uninstall_purge` | `false` | also delete config/logs/content (Linux) or the install folder (Windows) |
| `nginx_uninstall_remove_repo` | `false` | Linux: also remove the nginx.org repo definition |
| `nginx_setup_repo` | `true` | Linux: add the nginx.org stable repo |
| `nginx_supported_el_majors` | `["9"]` | EL major versions the role accepts |
| `nginx_allow_distro_switch` | `false` | Ubuntu: allow replacing Ubuntu's own nginx packages with nginx.org's |
| `nginx_linux_backup_dir` | `/var/backups` | `/etc/nginx` is copied to `nginx-conf-<timestamp>/` here |
| `nginx_win_parent` | `C:\` | parent of the `nginx-<version>` folders |
| `nginx_win_copy_dirs` | `[conf, html]` | carried over to the new folder on upgrade (add `ssl` etc. if outside `conf`) |
| `nginx_win_backup_dir` | `C:\nginx-backups` | `conf` zips are written here |
| `nginx_win_temp` | `C:\Windows\Temp` | download location |
| `nginx_win_download_url` | nginx.org zip for `nginx_version` | point at an internal mirror if needed |
| `nginx_win_download_checksum` | `""` | optional SHA-256 of the nginx zip (download and manual zip) |
| `nginx_win_nssm_exe` | `C:\nssm\nssm.exe` | full path (downloaded if missing) or `nssm` if it is on PATH |
| `nginx_win_nssm_url` | nssm.cc 2.24 zip | point at an internal mirror if nssm.cc is unreliable |
| `ignore_nginx_download` | `false` | Windows offline mode for nginx (see above) |
| `nginx_win_nginx_zip` | `""` | manual nginx zip on the host; empty = `<nginx_win_temp>\nginx-<version>.zip` |
| `ignore_nssm_download` | `false` | Windows offline mode for NSSM (see above) |
| `nginx_win_nssm_zip` | `""` | manual NSSM zip on the host; empty = `<nginx_win_temp>\nssm.zip` |
| `nginx_serial` | `1` | used by the bundled `nginx.yml` playbook: hosts changed at a time |

## Tested

On real hosts (Rocky Linux 9.9 and Windows Server 2022 over Win32-OpenSSH), with every `examples/` playbook:
dry-run install/upgrade/uninstall, install, install re-run (converges) and refusal to install over a different version, upgrade with config + content kept,
downgrade (both platforms), no-op re-runs, Windows automatic rollback (forced failure after the switch), uninstall
without confirmation (refused), uninstall with and without purge, and the Windows offline mode (missing files,
checksum mismatch, path with spaces). `ansible-lint` (production profile, no skipped rules) and `--syntax-check` pass.

**Not tested:** RHEL 9, Ubuntu, Windows Server 2019 / 2025.

## Things to know

* **Linux has no automatic rollback.** The role validates the config with the new binary before restarting, and
  the `/etc/nginx` backup is taken first; go back with `examples/downgrade.yml`.
* **RHEL/Rocky uninstall without purge**: rpm removes config files you never edited and renames edited ones to
  `*.rpmsave`, so `/etc/nginx` is not left intact. The backup under `nginx_linux_backup_dir` is the full copy.
* **SELinux (enforcing)**: `nginx -t` run before the first start would leave `/run/nginx.pid` with the wrong label
  and the service would fail to start; the role removes that stale file before the first start.
* **Port 80**: the packaged default config listens on 80. If something else (e.g. httpd) is on 80, the start fails.
* **Dry runs on Linux still configure the nginx.org repo** (and disable the AppStream nginx module on EL) so the
  package can be downloaded; nothing is installed and the service is not touched.
* **Windows upgrades keep the old `C:\nginx-<old>` folder** as the rollback target, and `examples/downgrade.yml`
  re-uses it. Purge only removes the folder the service was running from; old version folders and
  `C:\nginx-backups` stay until you delete them.
* **Windows config paths**: after an upgrade the role lists config lines that still mention the old folder name
  (absolute paths in `nginx.conf`); fix those by hand.
* **NSSM** 2.24 (2014) is the last release and nssm.cc is often unavailable; downloads are retried, but for
  production use `nginx_win_nssm_url` (internal mirror) or the offline mode.
* **Ubuntu's own nginx packages** use `sites-enabled`; nginx.org's use `conf.d`. The role stops unless
  `nginx_allow_distro_switch: true`, and never migrates or deletes existing vhost configs.
* **Win32-OpenSSH targets** (`ansible_connection=ssh`, `ansible_shell_type=powershell`): set the OpenSSH default shell
  to PowerShell, or modules fail with *"-EncodedCommand is not properly encoded"*:
  `New-ItemProperty HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -PropertyType String -Force`
* The role does not open firewall ports (firewalld, ufw, Windows Firewall).

## License

MIT
