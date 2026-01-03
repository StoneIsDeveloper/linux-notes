# File Commands

## Table of Contents
- [Create and edit](#create-and-edit)
- [View content](#view-content)
- [Compare and search](#compare-and-search)
- [Archive and compress](#archive-and-compress)


## Create and edit
- `touch notes.txt` : create empty file
- `nano notes.txt` : simple editor
- `vim notes.txt` : powerful editor

## View content
- `cat notes.txt` : print file
- `less notes.txt` : paged view
- `head -n 20 notes.txt` : first 20 lines
- `tail -n 50 notes.txt` : last 50 lines
- `tail -f /var/log/syslog` : follow file

## Compare and search
- `diff a.txt b.txt` : compare files
- `grep -n "ERROR" app.log` : search with line numbers
- `rg "pattern" .` : fast recursive search

## Archive and compress
- `tar -czf backup.tgz /etc` : create tar.gz
- `tar -xzf backup.tgz` : extract tar.gz
- `gzip -k file.txt` : compress, keep original
