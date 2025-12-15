# Privilege Escalation Enumeration - Code Part Two (10.10.11.82)

## User Context
- **User**: marco
- **UID/GID**: uid=1000(marco) gid=1000(marco)
- **Groups**: marco, **backups** (GID 1003)
- **Kernel**: Linux 5.4.0-216-generic (Ubuntu 20.04.6 LTS)

## KEY FINDING #1: SUDO PRIVILEGES

**CRITICAL**: User marco can run the following with sudo WITHOUT password:
```
(ALL : ALL) NOPASSWD: /usr/local/bin/npbackup-cli
```

This is our PRIMARY escalation vector!

## Details on npbackup-cli

### Location and Directory Permissions
- **Binary**: /usr/local/bin/npbackup-cli
- **Directory**: /opt/npbackup-cli (owned by root:backups, drwxr-x---)
- **Marco is in the 'backups' group** - can read /opt/npbackup-cli/

### What is NPBackup?
NPBackup is a backup solution. The CLI tool likely handles backup operations.
Running with sudo means it operates with root privileges.

### Potential Attack Vectors:
1. **Command Injection**: Check if npbackup-cli accepts user input that isn't sanitized
2. **Config File Manipulation**: If we can control config files that npbackup reads
3. **Arbitrary File Read/Write**: Backup tools often read/write files - might abuse this
4. **Python Script**: If it's a Python script, might find code execution paths
5. **Environment Variables**: Check if it's vulnerable to PATH hijacking or lib injection

## Other Findings

### SUID Binaries
Standard binaries found - nothing unusual:
- /tmp/... (interesting but standard)
- Standard system binaries (/usr/bin/su, sudo, passwd, etc.)

### Capabilities
Nothing exploitable - only standard network capabilities

### Crontabs
- Standard system crontabs only
- No user crontabs accessible
- No exploitable cron jobs found

### Internal Services
```
Port 53: DNS (127.0.0.53) - systemd-resolved
Port 22: SSH (0.0.0.0)
Port 8000: UNKNOWN SERVICE (0.0.0.0) - INVESTIGATE THIS
```

### Users
- marco (our user)
- app (cannot access /home/app)

### Interesting Directories
- /opt owned by root:backups (marco is in backups group!)
- /opt/npbackup-cli exists

## Action Plan

### PRIORITY 1: Investigate npbackup-cli
1. Examine the binary/script at /usr/local/bin/npbackup-cli
2. Check /opt/npbackup-cli directory contents
3. Look for config files
4. Run with --help to see available options
5. Test for command injection or file manipulation vulnerabilities

### PRIORITY 2: Check port 8000
- Service running on 0.0.0.0:8000
- Investigate what's running there

### PRIORITY 3: Explore backups group membership
- Check what other files/directories are accessible as 'backups' group
