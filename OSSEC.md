Needed commands with sudo access, without password in the target server:

`# which find`
`/bin/find`
`# which stat`
`/usr/bin/stat`
`# which sha1sum`
`/usr/bin/sha1sum`
`# which tail`
`/usr/bin/tail`

`# visudo`
`ssec   ALL=(ALL)       NOPASSWD:/bin/find, /usr/bin/stat, /usr/bin/sha1sum, /usr/bin/tail`


OSSEC Server
```
[root@ossec ossec]# cat agentless/ssh_integrity_check_linux_sudo
#!/usr/bin/env expect

# @(#) $Id: ./src/agentlessd/scripts/ssh_integrity_check_linux, 2011/09/08 dcid Exp $

# Agentless monitoring
#
# Copyright (C) 2009 Trend Micro Inc.
# All rights reserved.
#
# This program is a free software; you can redistribute it
# and/or modify it under the terms of the GNU General Public
# License (version 2) as published by the FSF - Free Software
# Foundation.


# Main script.
source "agentless/main.exp"


# SSHing to the box and passing the directories to check.
if [catch {
    spawn ssh $hostname
} loc_error] {
    send_user "ERROR: Opening connection: $loc_error.\n"
    exit 1;
}


source $sshsrc
source $susrc

set timeout 900
send "echo \"INFO: Starting.\"; for i in `sudo find $args 2>/dev/null | grep -v -f zgrep`;do sudo tail \$i >/dev/null 2>&1 && sha1=`sudo sha1sum \$i | cut -d \" \" -f 1` && echo FWD: `sudo stat --printf \"%s:%a:%u:%g\" \$i`:xxx:\$sha1 \$i; done; exit\r"
send "exit\r"

expect {
    timeout {
        send_user "ERROR: Timeout while running commands on host: $hostname .\n"
        exit 1;
    }
    eof {
        send_user "\nINFO: Finished.\n"
        exit 0;
    }
}

exit 0;
```