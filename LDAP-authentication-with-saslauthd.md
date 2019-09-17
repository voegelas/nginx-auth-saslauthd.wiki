Create the configuration file /etc/saslauthd.conf.

    touch /etc/saslauthd.conf
    chmod 0600 /etc/saslauthd.conf

Put your LDAP settings into the configuration file.

    ldap_servers: ldap://ad1.example.com ldap://ad2.example.com
    ldap_start_tls: yes
    ldap_tls_cacert_file: /etc/ssl/certs/EXAMPLE-ADS-CA.pem
    ldap_tls_check_peer: yes
    ldap_search_base: OU=Users,DC=EXAMPLE,DC=COM
    ldap_filter: (sAMAccountName=%U)
    ldap_bind_dn: CN=saslauthd,OU=Managers,DC=EXAMPLE,DC=COM
    ldap_password: secret

On Debian and Ubuntu, enable LDAP in /etc/default/saslauthd.

    START=yes
    MECHANISMS="ldap"
    MECH_OPTIONS=""