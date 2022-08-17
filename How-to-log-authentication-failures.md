The following Nginx configuration example shows how to log failed authentications to the syslog.

```nginx
http {
    map "$status $remote_user" $auth_failed {
        default 0;
        "~^401 ([^-]|..)" 1;
    }

    log_format auth '$status $remote_addr "$remote_user" "$request" "$http_user_agent"';

    server {
        access_log syslog:server=unix:/dev/log,facility=auth,severity=warn,nohostname auth if=$auth_failed;
    }
}
```