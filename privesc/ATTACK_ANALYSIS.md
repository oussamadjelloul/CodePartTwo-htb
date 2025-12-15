# NPBackup-CLI Privilege Escalation Analysis

## Key Findings

### 1. Binary Details
- **Location**: /usr/local/bin/npbackup-cli
- **Type**: Python script (393 bytes)
- **Sudo Access**: Can run as root with NOPASSWD
- **Version**: npbackup 3.0.1-linux (2025032101)

### 2. Script Contents
```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-
import re
import sys
from npbackup.__main__ import main
if __name__ == '__main__':
    # Block restricted flag
    if '--external-backend-binary' in sys.argv:
        print("Error: '--external-backend-binary' flag is restricted for use.")
        sys.exit(1)

    sys.argv[0] = re.sub(r'(-script\.pyw|\.exe)?$', '', sys.argv[0])
    sys.exit(main())
```

**SECURITY ISSUE**: The `--external-backend-binary` flag is explicitly blocked! This suggests it would allow running arbitrary binaries.

### 3. Configuration File
- **Location**: /home/marco/npbackup.conf
- **Backup Target**: /home/app/app/
- **Contains**: Encrypted repository URI and password
- **Config Flag**: `-c CONFIG_FILE` to specify alternate config

### 4. Interesting Features from Help

#### CRITICAL OPTIONS FOR EXPLOITATION:

1. **--raw RAW**: "Run raw command against backend. Use with --raw 'my raw backend command'"
   - This might allow command execution!

2. **--dump DUMP**: "Dump a specific file to stdout"
   - Can read arbitrary files as root!

3. **--restore RESTORE**: "Restore to path given by --restore"
   - Can write files as root!

4. **--stdin**: "Backup using data from stdin input"
   - Might be able to inject data

5. **-c CONFIG_FILE**: Use alternate config file
   - We control the config file content!

6. **--external-backend-binary** (BLOCKED)
   - They explicitly blocked this - must be the intended vector!

### 5. Python Module Location
- /usr/local/lib/python3.8/dist-packages/npbackup
- We should examine the source code

## Attack Vectors to Test

### Vector 1: --raw Command Execution
Try to run raw backend commands that might execute system commands

### Vector 2: --dump to Read /root/.ssh/id_rsa or /etc/shadow
Use dump feature to read root-owned files

### Vector 3: --restore to Write Files
Restore arbitrary files to sensitive locations (like /root/.ssh/authorized_keys)

### Vector 4: Config File Manipulation
Create malicious config with:
- pre_exec_commands (runs before backup)
- post_exec_commands (runs after backup)

### Vector 5: Python Module Hijacking
If we can write to /usr/local/lib/python3.8/dist-packages/npbackup, we could modify the module

### Vector 6: Bypass --external-backend-binary Block
The block is in the wrapper script. Maybe we can:
- Call npbackup.__main__ directly
- Modify sys.argv before the check
- Use a different method to set the flag

## Next Steps

1. Test --raw command for command injection
2. Examine npbackup Python module source code
3. Test pre_exec_commands in config file
4. Try to dump sensitive files
5. Look for CVEs in npbackup 3.0.1
