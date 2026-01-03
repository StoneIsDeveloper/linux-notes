# File System Basics

## Table of Contents
- [Navigation](#navigation)
- [Inspect disk usage](#inspect-disk-usage)
- [Create and remove](#create-and-remove)
- [Find files](#find-files)
- [Mounting](#mounting)


## Navigation
- `pwd` : print current directory
- `ls -la` : list all files with details
- `cd /path/to/dir` : change directory

## Inspect disk usage
- `df -h` : filesystem usage
- `du -sh *` : size of items in current dir

## Create and remove
- `mkdir -p dir/subdir` : create nested dirs
- `touch file.txt` : create empty file
- `rm -i file.txt` : interactive delete
- `rm -rf dir/` : remove dir tree (use carefully)

## Find files
- `find /var/log -type f -name "*.log"` : find by name
- `locate sshd_config` : fast lookup (requires updatedb)

## Mounting
- `lsblk` : list block devices
- `mount /dev/sdb1 /mnt/data` : mount device
- `umount /mnt/data` : unmount
