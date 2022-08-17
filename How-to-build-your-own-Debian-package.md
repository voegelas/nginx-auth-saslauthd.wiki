Let's create a virtual machine with [Vagrant](https://en.wikipedia.org/wiki/Vagrant_(software)).

```shell
mkdir test-nginx
cd test-nginx
vagrant init generic/ubuntu2204
vagrant up
vagrant ssh
```

Install the build dependencies.

```shell
sudo apt update
sudo apt install -y build-essential debhelper libmojolicious-perl libtemplate-perl
```

Get the source package.

```shell
wget -q --no-parent -r -nd -A .dsc,.diff.gz,.orig.tar.gz \
  --accept-regex nginx-auth-saslauthd \
  https://download.opensuse.org/repositories/home:/voegelas/xUbuntu_22.04/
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
sudo apt install -y libnss-systemd nginx sasl2-bin
echo START=yes | sudo tee -a /etc/default/saslauthd
sudo systemctl restart saslauthd.service
sudo dpkg -i nginx-auth-saslauthd_*.deb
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
sudo nginx -t
sudo nginx -s reload
```

Set the vagrant user's password to something that you can easily remember, for example "secret".

```shell
sudo passwd vagrant
```

Test the saslauthd daemon and nginx.

```shell
sudo testsaslauthd -s nginx -u vagrant -p 'secret'
wget -S -O - http://localhost/
wget -S -O - http://vagrant:secret@localhost/
```

Don't forget to configure [HTTPS](http://nginx.org/en/docs/http/ngx_http_ssl_module.html) on production.