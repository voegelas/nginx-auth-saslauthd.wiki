Let's create a virtual machine with [LXC](https://linuxcontainers.org/), for example.

```shell
lxc-create -n test-nginx -t download -- -d debian -r bookworm -a amd64
lxc-start -n test-nginx
env LC_ALL=C lxc-attach -n test-nginx
```

Install the build dependencies.

```shell
apt install -y build-essential debhelper libmojolicious-perl libtemplate-perl wget
```

Get the source package.

```shell
wget -q --no-parent -r -nd -A .dsc,.diff.gz,.orig.tar.gz \
  --accept-regex nginx-auth-saslauthd \
  https://download.opensuse.org/repositories/home:/voegelas/Debian_12/
```
    
Build the package.

```shell
dpkg-source -x nginx-auth-saslauthd_*.dsc
cd nginx-auth-saslauthd-*
dpkg-buildpackage -rfakeroot -uc -us
cd ..
```

Install the created package and its runtime dependencies.

```shell
apt install -y libnss-systemd nginx sasl2-bin
echo START=yes | tee -a /etc/default/saslauthd
systemctl restart saslauthd.service
dpkg -i nginx-auth-saslauthd_*.deb
```

Edit `/etc/nginx/sites-available/default`. Delegate the authentication to the saslauthd daemon with [auth_request](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html).

```nginx
location / {
    try_files $uri $uri/ =404;
    auth_request /auth;
}

location = /auth {
    internal;
    proxy_pass http://unix:/run/nginx-auth/saslauthd.sock:/auth-basic;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Realm "This is a test"; # Only ASCII characters are allowed
}
```

Reload the configuration.

```shell
nginx -t
nginx -s reload
```

Add a user and set the password to something that you can easily remember, for example "secret".

```shell
adduser testuser
```

Test the saslauthd daemon and nginx.

```shell
testsaslauthd -s nginx -u testuser -p 'secret'
wget -S -O - http://localhost/
wget -S -O - http://testuser:secret@localhost/
```

Don't forget to configure [HTTPS](http://nginx.org/en/docs/http/ngx_http_ssl_module.html) on production.