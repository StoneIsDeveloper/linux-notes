# Useful Scripts

## Table of Contents
- [Backup a directory to tar.gz](#backup-a-directory-to-targz)
- [Find large files](#find-large-files)
- [Show top CPU processes](#show-top-cpu-processes)
- [Tail multiple logs](#tail-multiple-logs)


## Backup a directory to tar.gz
```bash
#!/usr/bin/env bash
set -euo pipefail
src=${1:?"source dir"}
out=${2:?"output tar.gz"}
tar -czf "$out" "$src"
```

## Find large files
```bash
#!/usr/bin/env bash
set -euo pipefail
path=${1:-.}
find "$path" -type f -size +100M -print
```

## Show top CPU processes
```bash
#!/usr/bin/env bash
set -euo pipefail
ps -eo pid,comm,%cpu --sort=-%cpu | head -n 10
```

## Tail multiple logs
```bash
#!/usr/bin/env bash
set -euo pipefail
tail -F /var/log/syslog /var/log/auth.log
```
