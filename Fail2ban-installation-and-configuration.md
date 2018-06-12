# Fail2ban installation

Installation is pretty simple, just do

```bash
sudo apt-get update
sudo apt-get install fail2ban
```

and the default configuration of `fail2ban` with the `fail2ban-client` is installed on the system.


# Fail2ban configuration

At first a new filter has to be created. For this, create a new file, which we call `ssh-ban-root.conf`

```bash
sudo nano /etc/fail2ban/filder.d/ssh-ban-root.conf
```
and insert the text

```bash
[INCLUDES]

before = common.conf

[Definition]

_daemon = sshd

failregex = ^%(__prefix_line)spam_unix\(sshd:auth\):\s+authentication failure;\s*logname=\S*\s*uid=\d*\s*euid=\d*\s*tty=\S*\s*ruser=\S*\s*rhost=<HOST>\S*\s*user=(root|$

ignoreregex =

[Init]

maxlines = 10

journalmatch = _SYSTEMD_UNIT=sshd.service + _COMM=sshd

```

into it. Save it. Now we need to activate that in a local configuration. To create a local configuration perform

```bash

```

Note that the parent configuration file (which is the default file) should not be altered.



# Useful script options


## Check validation of regex in filter

To check a created regex (regular expression) for the current jail, it can be directly run either with a direct input

```bash
fail2ban-regex "<a text like expression>" /etc/fail2ban/filter.d/sshd-root.conf
```

or with a file

```bash
fail2ban-regex /var/log/auth.log /etc/fail2ban/filter.d/sshd-root.conf
```

## Check the jails

At first you can check, how many jail have been created for the current session of fail2ban.

```bash
sudo fail2ban-client status
```

Let's suppose that there is one jail (`ssh-ban-root`). To check how many IP addresses are inside this jail just perform

```bash
sudo fail2ban-client status ssh-ban-root
```


# Further references:
https://www.linode.com/docs/security/using-fail2ban-for-security/

https://serverfault.com/questions/158327/fail2ban-save-banned-ips-after-restart

https://serverfault.com/questions/340565/how-to-block-all-root-login-attempts-using-denyhosts-and-or-fail2ban

https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-14-04

https://security.stackexchange.com/questions/10869/fail2ban-does-not-ban-failed-root-login-attempt