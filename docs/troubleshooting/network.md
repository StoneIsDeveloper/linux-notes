# Troubleshoot Network

## Table of Contents
- [Interface and IP](#interface-and-ip)
- [Routing](#routing)
- [DNS](#dns)
- [Firewall](#firewall)
- [Logs](#logs)


## Interface and IP
- `ip a` : verify IP address
- `ip link` : link state
- `nmcli device status` : NetworkManager status

## Routing
- `ip route` : default route
- `ip route get 8.8.8.8` : path decision

## DNS
- `resolvectl status` : systemd-resolved
- `cat /etc/resolv.conf` : nameservers
- `dig example.com` : direct query

## Firewall
- `ufw status verbose`
- `iptables -S`

## Logs
- `journalctl -u NetworkManager -e`
- `journalctl -u systemd-networkd -e`
