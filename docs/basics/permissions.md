# Permissions Basics

## Table of Contents
- [View permissions](#view-permissions)
- [Change mode](#change-mode)
- [Change owner/group](#change-ownergroup)
- [Default permissions](#default-permissions)
- [Special bits](#special-bits)


## View permissions
- `ls -l` : show mode, owner, group
- `stat file.txt` : detailed metadata

## Change mode
- `chmod 644 file.txt` : rw-r--r--
- `chmod u+x script.sh` : add execute to owner
- `chmod -R 750 /srv/app` : recursive change

## Change owner/group
- `chown user file.txt` : change owner
- `chown user:group file.txt` : owner and group
- `chgrp group file.txt` : change group

## Default permissions
- `umask` : show default mask
- `umask 027` : set default mask for session

## Special bits
- `chmod u+s /usr/bin/passwd` : setuid
- `chmod g+s /srv/shared` : setgid on dir
- `chmod +t /tmp` : sticky bit
