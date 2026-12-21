# Ansible Role: qBittorrent

This role installs the nox version (without graphical environment) of qBittorrent, using the [qbittorrent-nox-static](https://github.com/userdocs/qbittorrent-nox-static) builds, on Debian (tested on Debian 13 "Trixie"). It is configured following the [TRaSH guides](https://trash-guides.info/) for qBittorrent.

After running the role, the `qbittorrent` service will be available on the server. The application's web interface can be accessed at `http://{your-server-ip}:8090`.

## Requirements

None.

## Role Variables

Available variables are listed below, along with their default values (see `defaults/main.yml`).

```yaml
qbittorrent_repository_path: "/opt/qbittorrent/qbittorrent-nox"
```

Sets the destination path of the qBittorrent binary. Use a dedicated directory, as the role makes the system user `qbittorrent` its owner.

```yaml
qbittorrent_version: "5.3.1"
```

Sets the desired version of the qBittorrent application. The minimum supported version is `5.3.0`. Upgrading an existing installation from an older version is not supported.

```yaml
qbittorrent_libtorrent_version: "2.1.3"
```

Sets the desired version of `libtorrent`. The combination of both versions must exist in the [qbittorrent-nox-static releases](https://github.com/userdocs/qbittorrent-nox-static/releases).

```yaml
qbittorrent_systemd_template: qbittorrent-nox.service.j2
```

The template to use when generating the systemd service.

```yaml
qbittorrent_admin_username: "admin"
qbittorrent_admin_password: "password"
```

Username and password for the qBittorrent WebUI. If they are changed from the WebUI, the role will set them back to these values. The provided values are only for testing or temporary use; a production qBittorrent instance must have a strong private password, kept in an Ansible Vault-encrypted variable.

> [!WARNING]
> `qbittorrent_admin_password` cannot be empty.

```yaml
qbittorrent_incoming_port: 5000
```

Port for incoming connections.

```yaml
qbittorrent_manage_incoming_port: true
```

Set to `false` when something else manages the listening port, like a VPN or proxy; `qbittorrent_incoming_port` is then ignored.

```yaml
qbittorrent_save_path: "/data/torrents"
```

Path to the folder where torrents will be stored by default.

```yaml
qbittorrent_protocol: 1
```

The BitTorrent protocol used: `0` (TCP and μTP), `1` (TCP) or `2` (μTP).

```yaml
qbittorrent_max_connections: 500
qbittorrent_max_connections_per_torrent: 100
qbittorrent_max_upload_slots: 8
qbittorrent_max_upload_slots_per_torrent: 4
```

Set the maximum number of global connections, connections per torrent, global upload slots and upload slots per torrent.

```yaml
qbittorrent_download_limit: 0
qbittorrent_upload_limit: 0
```

Global download and upload limits, in bytes per second. `0` means unlimited. For a home connection that you share with others, it is best practice to set the upload and download rates to about 70-80% of your maximum speeds.

```yaml
qbittorrent_alternative_download_limit: 0
qbittorrent_alternative_upload_limit: 0
```

Alternative download and upload limits, in bytes per second. They are applied on schedule when `qbittorrent_enable_schedule_alternative_limits` is set to `true`.

```yaml
qbittorrent_enable_schedule_alternative_limits: false
```

Enable or disable the schedule for the alternative limits.

```yaml
qbittorrent_schedule_starting_hour: "08"
qbittorrent_schedule_starting_min: "00"
```

The hour and minute when the alternative limits start.

```yaml
qbittorrent_schedule_ending_hour: "20"
qbittorrent_schedule_ending_min: "00"
```

The hour and minute when the alternative limits end.

```yaml
qbittorrent_scheduler_day: 0
```

Days when the schedule is applied: `0` (every day), `1` (weekdays), `2` (weekends) or `3` to `9` (Monday to Sunday).

```yaml
qbittorrent_queueing_enabled: true
```

If set to `false`, there is no queue and all torrents are active at the same time.

```yaml
qbittorrent_max_active_downloads: 3
qbittorrent_max_active_uploads: 3
qbittorrent_max_active_torrents: 5
```

Set the maximum number of active downloads, active uploads and total active torrents. Only used when `qbittorrent_queueing_enabled` is `true`.

```yaml
qbittorrent_enable_ratio_reaches: false
qbittorrent_enable_seeding_time_reaches: false
qbittorrent_enable_inactive_seeding_time_reaches: false
```

When `false`, the role disables the corresponding seeding limit. Setting them to `true` only leaves the current limits untouched; their values must be set in the WebUI.

```yaml
qbittorrent_bypass_local_auth: false
```

Set to `true` to disable the login for clients on the same host (localhost). Never enable it when using a reverse proxy.

```yaml
qbittorrent_enable_bypass_auth_whitelist: true
qbittorrent_bypass_auth_whitelist: ""
```

When `qbittorrent_enable_bypass_auth_whitelist` is set to `true`, the subnets or IPs defined in `qbittorrent_bypass_auth_whitelist` (comma-separated) can access without logging in.

```yaml
qbittorrent_enable_clickjacking: false
```

Enable or disable the clickjacking protection. TRaSH guides suggest `false`, as the protection can cause problems with control panels like Homarr, Heimdall, etc. If you don't use one, `true` is safer.

```yaml
qbittorrent_categories: []
```

List of categories to create, each with a `category` name and an optional `save_path`. Categories not listed here are left untouched.

## Dependencies

None.

## Example Playbook

```yaml
- hosts: server
  become: true
  vars_files:
    - vars/main.yml
    - /path/to/your/vault.yml
  roles:
    - qbittorrent
```

Inside `vars/main.yml`:

```yaml
qbittorrent_version: "5.3.1"
qbittorrent_libtorrent_version: "2.1.3"

qbittorrent_admin_username: "admin"
qbittorrent_admin_password: "{{ vault_qbittorrent_admin_password }}"

qbittorrent_save_path: "/desired/default/save/path"

qbittorrent_bypass_auth_whitelist: "10.0.0.0/24"

qbittorrent_categories:
  - category: movies
    save_path: /data/torrents/movies
  - category: tv
    save_path: /data/torrents/tv
```

## License

MIT

This role's paths are based on the [TRaSH Guides](https://github.com/TRaSH-Guides/Guides), Copyright (c) 2021 TRaSH, licensed under the MIT License.

## Author Information

This role was created in 2026 by [tonirp26](https://github.com/tonirp26).
