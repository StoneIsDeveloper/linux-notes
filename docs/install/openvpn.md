# Install OpenVPN

## Table of Contents
- [Install (Ubuntu)](#install-ubuntu)
- [Client config](#client-config)
- [systemd client](#systemd-client)
- [Tips](#tips)


## Install (Ubuntu)
- `sudo apt update`
- `sudo apt install -y openvpn`

## Client config
- Place `.ovpn` file in `/etc/openvpn/client/`
- `sudo openvpn --config /etc/openvpn/client/client.ovpn`

## systemd client
- `sudo systemctl enable --now openvpn-client@client`
- `systemctl status openvpn-client@client`
- `journalctl -u openvpn-client@client -e`

## Tips
- Use `--verb 3` for more log detail
- Confirm routes with `ip route`
