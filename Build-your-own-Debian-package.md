This document shows how to create a Debian package for nginx-auth-saslauthd.

First, set up Linux Containers as described in https://linuxcontainers.org/lxd/getting-started-cli/.

nginx-auth-saslauthd works with Mojolicious 7.27 and above, but the tests require Mojolicous 8. Let's create a container named "disco-dingo".

    lxc launch ubuntu:19.04 disco-dingo
    lxc exec disco-dingo -- /bin/bash

Install several packages in your new container.

    apt update
    apt install -y libmojolicious-perl \
     build-essential debhelper dh-systemd curl git

Use the container's existing "ubuntu" user to build the package.

    su - ubuntu

    git clone https://github.com/voegelas/debian-mystuff

    cd debian-mystuff/nginx-auth-saslauthd
    debian/rules get-orig-source
    dpkg-buildpackage -rfakeroot -uc -us

    exit

Let's install the created package, nginx and the saslauthd daemon.

    cd ~ubuntu/debian-mystuff
    apt install -y nginx sasl2-bin
    sed -i 's/^START=no/START=yes/' /etc/default/saslauthd
    systemctl enable saslauthd.service
    systemctl start saslauthd.service
    dpkg -i nginx-auth-saslauthd_*.deb

Edit /etc/nginx/sites-available/default. Delegate the authentication to the saslauthd daemon with [auth_request](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html).

    location / {
        try_files $uri $uri/ =404;
        auth_request /auth;
    }

    location = /auth {
        internal;
        proxy_pass http://127.0.0.1:8008/auth-basic;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header X-Realm "This is a test"; # Only ASCII characters are allowed
    }

Reload the configuration.

    nginx -t
    nginx -s reload

Set the "ubuntu" user's password to something that you can easily remember, for example "secret".

    passwd ubuntu

Test the saslauthd daemon and nginx.

    testsaslauthd -u ubuntu -p 'secret'
    curl -v http://127.0.0.1/
    curl -v -u 'ubuntu:secret' http://127.0.0.1/

Don't forget to configure [HTTPS](http://nginx.org/en/docs/http/ngx_http_ssl_module.html) on production.

You can stop and delete the container by running the below commands on your host system.

    lxc stop disco-dingo
    lxc delete disco-dingo