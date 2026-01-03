# Process Commands

## Table of Contents
- [Inspect](#inspect)
- [Manage](#manage)
- [Services (systemd)](#services-systemd)


## Inspect
- `ps aux` : list all processes
- `ps -ef | grep nginx` : filter by name
- `top` : live process view
- `htop` : interactive view (if installed)

## Manage
- `kill -15 <pid>` : graceful stop
- `kill -9 <pid>` : force stop
- `pkill -f "python app.py"` : kill by pattern
- `nice -n 10 command` : lower priority

## Services (systemd)
- `systemctl status ssh` : service status
- `systemctl start ssh` : start service
- `systemctl enable ssh` : enable on boot
- `journalctl -u ssh -e` : service logs
