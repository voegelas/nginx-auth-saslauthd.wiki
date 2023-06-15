# nginx-auth-saslauthd

[![Workflow Status](https://github.com/voegelas/nginx-auth-saslauthd/actions/workflows/linux.yml/badge.svg?branch=master)](https://github.com/voegelas/nginx-auth-saslauthd/actions)
[![Coverage Status](https://coveralls.io/repos/github/voegelas/nginx-auth-saslauthd/badge.svg?branch=master)](https://coveralls.io/github/voegelas/nginx-auth-saslauthd?branch=master)
[![build result](https://build.opensuse.org/projects/home:voegelas/packages/nginx-auth-saslauthd/badge.svg?type=default)](https://build.opensuse.org/package/show/home:voegelas/nginx-auth-saslauthd)

This [nginx](https://nginx.org/) utility verifies web users with [Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) and [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol), [PAM](https://en.wikipedia.org/wiki/Pluggable_authentication_module) or other mechanisms supported by the saslauthd daemon from [Cyrus SASL](https://www.cyrusimap.org/sasl/). Authentication requests are forwarded from nginx with the [auth_request](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html)
directive.

* [[Documentation|Documentation]]
* [Debian and RPM packages](https://build.opensuse.org/package/show/home:voegelas/nginx-auth-saslauthd)
* [[How to build your own Debian package|How to build your own Debian package]]
* [[How to use saslauthd with LDAP|How to use saslauthd with LDAP]]
* [[How to use saslauthd with IMAP|How to use saslauthd with IMAP]]
* [[How to protect saslauthd with systemd|How to protect saslauthd with systemd]]
* [[How to use SOGo with Nginx and Basic authentication|How to use SOGo with Nginx and Basic authentication]]
* [[How to log authentication failures|How to log authentication failures]]