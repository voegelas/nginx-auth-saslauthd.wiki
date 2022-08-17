Create the configuration file `/etc/saslauthd.conf`.

```shell
touch /etc/saslauthd.conf
chmod 0600 /etc/saslauthd.conf
```

On **Fedora**, install the package **cyrus-sasl** and read the `saslauthd(8)` manual page for information on [[how to run the saslauthd daemon unprivileged|How to protect saslauthd with systemd]] as user **saslauth**.

```shell
touch /etc/saslauthd.conf
chgrp saslauth /etc/saslauthd.conf
chmod 0640 /etc/saslauthd.conf
```

Put your **LDAP settings** into `/etc/saslauthd.conf`.

```yaml
ldap_servers: ldap://ad1.example.com ldap://ad2.example.com
ldap_start_tls: yes
ldap_tls_cacert_file: /etc/ssl/certs/EXAMPLE-ADS-CA.pem
ldap_tls_check_peer: yes
ldap_search_base: OU=Users,DC=EXAMPLE,DC=COM
ldap_filter: (sAMAccountName=%U)
ldap_bind_dn: CN=saslauthd,OU=Managers,DC=EXAMPLE,DC=COM
ldap_password: secret
```

On **Debian** and **Ubuntu**, install the package **sasl2-bin** and enable LDAP in `/etc/default/saslauthd`. Add system users that will communicate with saslauthd to the **sasl** group.

```shell
START=yes
MECHANISMS="ldap"
MECH_OPTIONS=""
OPTIONS="-c -m /run/saslauthd"
```

On **Fedora**, install the package **cyrus-sasl** and edit `/etc/sysconfig/saslauthd`.

```shell
MECH=ldap
FLAGS="-c"
```

On **Mageia**, install the package **cyrus-sasl** and edit `/etc/sysconfig/saslauthd`.

```shell
SASL_AUTHMECH=ldap
SASLAUTHD_OPTS="-c"
```

On **openSUSE**, install the package **cyrus-sasl-saslauthd** and edit `/etc/sysconfig/saslauthd`.

```shell
SASLAUTHD_AUTHMECH=ldap
SASLAUTHD_PARAMS="-c"
```

Enable and start the service.

```shell
sudo systemctl enable saslauthd.service
sudo systemctl restart saslauthd.service
```

Test your setup.

```shell
unset HISTFILE
sudo testsaslauthd -u $USER -p 'your password'
```