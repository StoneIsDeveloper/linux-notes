# Network Commands

## Table of Contents
- [Interfaces](#interfaces)
- [Connectivity](#connectivity)
- [DNS](#dns)
- [Ports](#ports)
- [Firewalls](#firewalls)


## Interfaces
- `ip a` : show interfaces
- `ip link set <iface> up` : bring interface up
- `ip route` : view routing table

## Connectivity
- `ping -c 4 8.8.8.8` : basic reachability
- `curl -I https://example.com` : fetch headers
- `wget -qO- https://example.com` : fetch body

## DNS
- `dig example.com` : DNS query
- `nslookup example.com` : legacy lookup

## Ports
- `ss -tulpn` : listening sockets
- `lsof -i :8080` : who uses port 8080
- `nc -zv host 22` : check port

## Firewalls
- `ufw status` : show UFW rules
- `iptables -L -n` : list iptables rules
