---
title: "OpenSSH server"
sidebar_position: 14
---

# OpenSSH server {#openssh-server}

NethSecurity uses Dropbear as SSH server. Dropbear already uses a post-quantum
key exchange, but its host keys are not post-quantum. OpenSSH, already
installed for remote support, can replace Dropbear and add a post-quantum
ML-DSA host key (`ssh-mldsa44-ed25519`).

The switch is a manual change: the web interface does not support it.

Requirements:

- NethSecurity 8.9 or later, with OpenSSH 10.6
- console access to the firewall, in case SSH stops working

:::warning

Do not use this procedure on a [high availability](../high-availability/ha_overview_features_limitations.md)
cluster: the change is not copied to the backup node.

:::

## Switching to OpenSSH {#switching-to-openssh}

1. Open a terminal window on the firewall.
2. Copy the Dropbear host keys to OpenSSH, so clients see the same host keys,
   and create the ML-DSA host key:

``` bash
for t in ed25519 rsa; do
  dropbearconvert dropbear openssh /etc/dropbear/dropbear_${t}_host_key /etc/ssh/ssh_host_${t}_key
  chmod 600 /etc/ssh/ssh_host_${t}_key
  ssh-keygen -y -f /etc/ssh/ssh_host_${t}_key > /etc/ssh/ssh_host_${t}_key.pub
done
ssh-keygen -q -N "" -t mldsa44-ed25519 -f /etc/ssh/ssh_host_mldsa44_ed25519_key
```

3. Configure OpenSSH to use the ML-DSA key and the SSH keys of the web interface,
   keep its files on upgrade, then check the configuration:

``` bash
cat > /etc/ssh/sshd_config.d/nethsecurity.conf <<EOF
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
AuthorizedKeysFile /etc/dropbear/authorized_keys
PermitRootLogin yes
EOF
echo /etc/ssh/ >> /etc/sysupgrade.conf
mkdir -p -m 0700 /var/empty && sshd -t && echo OK
```

   To allow only SSH key logins, set `PermitRootLogin prohibit-password` instead
   of `yes`.

4. Add these lines to `/etc/rc.local`, before `exit 0`, so OpenSSH also runs
   after a reboot or an update:

``` bash
# use OpenSSH instead of Dropbear
/etc/init.d/dropbear stop
/etc/init.d/dropbear disable
/etc/init.d/sshd enable
/etc/init.d/sshd start
```

5. Switch the server. The command runs in the background, so it completes even
   if the current SSH session drops:

``` bash
setsid sh -c "sleep 2; /etc/init.d/dropbear disable; /etc/init.d/dropbear stop; /etc/init.d/sshd enable; /etc/init.d/sshd start" >/dev/null 2>&1 </dev/null &
```

6. Open a new SSH session to check that login works before closing the current
   one.

## Brute force protection {#openssh-brute-force-protection}

The SSH protection of [brute force attack blocking](../security/threat_shield_ip.md#brute_force-section) reads
only Dropbear logs. To also ban the hosts that fail OpenSSH logins, create the
file `/etc/fail2ban/jail.d/95-openssh.local`:

``` ini
[openssh]
enabled = true
filter = sshd[_daemon="sshd(?:-session)?", mode=aggressive]
maxretry = 3
action = %(ns_banaction)s
         ns-insights[scenario=nethsecurity/ssh-bruteforce]
```

Then apply it:

``` bash
/usr/libexec/ts-fail2ban
/etc/init.d/fail2ban restart
```

The rule works only when brute force protection is enabled, and it is kept on
update.

## Clients {#openssh-clients}

Clients with OpenSSH 10.6 or later learn the ML-DSA key with:

``` bash
ssh -o UpdateHostKeys=yes root@FIREWALL true
```

By default clients still check the Ed25519 key first. To check the ML-DSA key,
add these lines to the client `~/.ssh/config`:

``` text
Host FIREWALL
    HostKeyAlgorithms ^ssh-mldsa44-ed25519
```

## Limits {#openssh-limits}

- The SSH settings of the web interface, like the port and password login, have
  no effect. Edit `/etc/ssh/sshd_config.d/nethsecurity.conf` instead, then run
  `/etc/init.d/sshd restart`. The SSH keys page still works.
- During boot, Dropbear runs until `/etc/rc.local` switches to OpenSSH.
- Service monitoring does not check OpenSSH.
- The `openssh` rule also counts failed logins to the
  [remote support](../system/remote_support.md) server.

## Switching back to Dropbear {#switching-back-to-dropbear}

1. Remove the lines added to `/etc/rc.local`.
2. Switch the server:

``` bash
setsid sh -c "sleep 2; /etc/init.d/sshd stop; /etc/init.d/sshd disable; /etc/init.d/dropbear enable; /etc/init.d/dropbear start" >/dev/null 2>&1 </dev/null &
```

3. Optionally, remove `/etc/fail2ban/jail.d/95-openssh.local`,
   `/etc/ssh/sshd_config.d/nethsecurity.conf` and the `/etc/ssh/` line in
   `/etc/sysupgrade.conf`.
