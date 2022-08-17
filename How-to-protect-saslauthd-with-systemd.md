The settings `IPAddressAllow=localhost` and `IPAddressDeny=any` restrict the network access to services on the saslauthd daemon's host. Adapt or remove these settings if your LDAP servers are on remote hosts. See [systemd.resource-control(5)](https://www.freedesktop.org/software/systemd/man/systemd.resource-control.html) for details. Depending on your saslauthd setup you may have to tune other settings. See  [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/systemd.exec.html) for more information.

Check your systemd configuration with:

```shell
systemd-analyze security saslauthd.service
```

Enable your configuration with:

```shell
systemctl daemon-reload
systemctl restart saslauthd.service
```

Test your new setup:

```shell
unset HISTFILE
/usr/sbin/testsaslauthd -s login -u $USER -p 'your password'
```

Adapt the systemd configuration if your security settings are too tight.