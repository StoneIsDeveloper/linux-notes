# Troubleshoot Service Start

## Table of Contents
- [Common checks](#common-checks)
- [Validate unit](#validate-unit)
- [Permissions](#permissions)
- [Port conflicts](#port-conflicts)
- [Reset state](#reset-state)


## Common checks
- `systemctl status <service>` : service state
- `journalctl -u <service> -e` : recent logs
- `journalctl -u <service> -n 200` : last 200 lines

## Validate unit
- `systemd-analyze verify /etc/systemd/system/<service>.service`
- `systemctl cat <service>` : view unit file

## Permissions
- `ls -l /etc/systemd/system/<service>.service`
- `namei -l /path/to/binary` : check path permissions

## Port conflicts
- `ss -tulpn | grep <port>`
- `lsof -i :<port>`

## Reset state
- `systemctl daemon-reload`
- `systemctl reset-failed <service>`
- `systemctl restart <service>`
