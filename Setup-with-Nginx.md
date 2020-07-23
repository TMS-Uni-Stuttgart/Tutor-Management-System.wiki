# Introduction

This section covers how to set up [nginx][nginx] for the Tutor-Management-System (or your server in general). It assumes that nginx runs in a docker container as explained in the [installation guide][installation-doc].

# Folder structure

Create a folder `nginx/` and make sure that it is mounted in the `/etc/nginx` path as a volumne in the nginx container. While the inner structure of the `nginx/` folder is up to you this guide assumes the following one:

```
- nginx/
  - conf.d/
    - sites-available/
      + tms.conf
    - sites-enabled/
      + tms.conf (symbolic link)
  + common_location.conf
  + common.conf
  + nginx.conf
  + ssl.conf
```

Furthermore one needs a `ssl/` folder containing the certificats and keys.

<!-- TODO: WHAT?! -->

# File contents

This section covers the different `.conf` files, their contents and a short description of each. All of the presented content is the bare minimum required to run the Tutor-Management-System with the nginx proxy. However, nginx provides more configuration options which are not covered here. For more information refer to the [nginx documentatio][nginx] on their website.

## nginx.conf

This file sets up the general nginx configuration.

```
events {
  worker_connections  1024;  ## Default: 1024
}

http {
  include /etc/nginx/conf.d/sites-enabled/*.conf;
}
```

## ssl.conf

<!-- TODO: Replace the paths to the keys / certs with variables. -->

The content of this file will be included in the configuration of every site that should use TLS.

```
ssl_protocols               TLSv1 TLSv1.1 TLSv1.2;
ssl_ecdh_curve              secp384r1;
ssl_ciphers                 "ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384 OLD_TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256 OLD_TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256";
ssl_prefer_server_ciphers   on;
ssl_dhparam                 /etc/nginx/dhparams.pem;
ssl_certificate             /etc/ssl/private/fullchain.pem;
ssl_certificate_key         /etc/ssl/private/privkey.pem;
ssl_session_timeout         10m;
ssl_session_cache           shared:SSL:10m;
ssl_session_tickets         off;
ssl_stapling                on;
ssl_stapling_verify         on;
```

## common.conf

The content of this file will be included in the configuration for the sites handled by this proxy. This way common configuration settings do not need to be repeated.

```
add_header Strict-Transport-Security    "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options              SAMEORIGIN;
add_header X-Content-Type-Options       nosniff;
add_header X-XSS-Protection             "1; mode=block";
```

## common_location.conf

The content of this file will be included in the configurations of the different locations of the sites. This way common configuration settings do not need to be repeated.

```
proxy_set_header    X-Real-IP           $remote_addr;
proxy_set_header    X-Forwarded-For     $proxy_add_x_forwarded_for;
proxy_set_header    X-Forwarded-Proto   $scheme;
proxy_set_header    Host                $host;
proxy_set_header    X-Forwarded-Host    $host;
proxy_set_header    X-Forwarded-Port    $server_port;
```

## tms.conf

This files contains the configurations for the Tutor-Management-System. Please remember to replace **all `<URL>` placeholders** with the correct URL or other URI under which the server is available.

The example below assumes that the TMS server is running in a container called `tms-server` inside the same _docker network_ than the nginx container. If the container has a different name (in the network) change the `tms-server` occurences with the correct name aswell the correct port from the TMS docker container.

> ⚠ Please note: If the TMS is not served from the root the `prefix` setting on the server must be configured accordingly (see [application configuration](https://github.com/Dudrie/Tutor-Management-System/wiki/Configuration#applicationconfiguration)).

```
upstream tms {
  server tms-server:8080;
}

server {
  listen 80;
  server_name <URL>;

  return 301 https://$host$request_uri;
}

server {
  listen 443 ssl;
  server_name <URL>;

  include       /etc/nginx/common.conf;
  include       /etc/nginx/ssl.conf;

  location / {
    include /etc/nginx/common_location.conf;
    proxy_pass http://tms-server:8080;
  }
}

server {
  listen 8443 ssl;
  server_name <URL>;

  include       /etc/nginx/common.conf;
  include       /etc/nginx/ssl.conf;

  location / {
    include /etc/nginx/common_location.conf;
    proxy_pass http://tms-server:8080;
  }
}
```

[nginx]: https://www.nginx.com/
[installation-doc]: https://github.com/Dudrie/Tutor-Management-System/wiki/Installation
