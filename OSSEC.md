Upgrade OSSEC:

Download public key and import it to keyring:

`$ wget https://ossec.github.io/files/OSSEC-ARCHIVE-KEY.asc`

```
gpg: /home/user/.gnupg/trustdb.gpg: trustdb created
gpg: key 2D8387B7: public key "Scott R. Shinn <scott@atomicorp.com>" imported
gpg: Total number processed: 1
gpg:               imported: 1  (RSA: 1)
```

Download new release tarball and check integrity:

```
$ gpg ossec-hids-2.8.3.tar.gz.asc
gpg: Signature made Tue 20 Dec 2016 06:35:58 PM EET using RSA key ID 2D8387B7
gpg: Good signature from "Scott R. Shinn <scott@atomicorp.com>"
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: B50F B194 7A0A E311 45D0  5FAD EE1B 0E6B 2D83 87B7
```

Extract tarball and run the install.sh script. After the upgrade check the permissions of /var/ossec/.ssh. The folder must belong to ossec user.


Check OSSEC version:
```
[root@ossec ossec]# /var/ossec/bin/ossec-execd -V

OSSEC HIDS v2.8 - Trend Micro Inc.
```
Needed commands with sudo access, without password in the target server:

```
# which find
/bin/find
# which stat
/usr/bin/stat
# which sha1sum
/usr/bin/sha1sum
# which tail
/usr/bin/tail

# visudo
ossec   ALL=(ALL)       NOPASSWD:/bin/find, /usr/bin/stat, /usr/bin/sha1sum, /usr/bin/tail
```

OSSEC Server:

Linux integrity script with sudo:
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

if { ![ file exists exclude.txt ] } { send "touch exclude.txt\r" }

send "echo \"INFO: Starting.\"; for i in `sudo find $args 2>/dev/null | grep -v -f exclude.txt`;do sudo tail \$i >/dev/null 2>&1 && sha1=`sudo sha1sum \$i | cut -d \" \" -f 1` && echo FWD: `sudo stat --printf \"%s:%a:%u:%g\" \$i`:xxx:\$sha1 \$i; done; exit\r"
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

At the home directory of the ossec user in the monitored server, the file `exclude` MUST be present. In the file a list of regex will be matched against the files and any match will be excluded from monitoring.

Enable the agentless monitoring:

`# /var/ossec/bin/ossec-control enable agentless`

And provide the SSH authentication to the host you want to access. For Cisco devices (PIX, routers, etc), you need to provide an additional parameter for the enable password. The same thing applies if you want to add support for “su”, it must be the additional parameter. In this example, I am adding a Linux box (example.net) and a PIX firewall (pix.fw.local):
```
# /var/ossec/agentless/register_host.sh add root@example.net mypass1
  *Host root@example.netl added.
# /var/ossec/agentless/register_host.sh add pix@pix.fw.local pixpass enablepass
  *Host pix@pix.fw.local added.

# /var/ossec/agentless/register_host.sh list
  *Available hosts:
pix@pix.fw.local
root@example.net
```
*Note* `register_host.sh` is a shell script, special characters may need to be escaped to not be interpreted by the shell.

If you want to use public key authentication instead of passwords, you need to provide NOPASS as the password and create the public key:

`# sudo -u ossec ssh-keygen`

It will create the public keys inside `/var/ossec/.ssh`. After that, just scp the public key to the remote box and your password less connection should work.