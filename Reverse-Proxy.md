#### NGINX

```
server {
  server_name changethis;

    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    ssl_early_data on;
    ssl_certificate /etc/letsencrypt/live/changethis/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/changethis/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload";
    resolver 1.1.1.1;

    ssl_trusted_certificate /etc/letsencrypt/live/changethis/chain.pem;
    ssl_stapling on;
    ssl_stapling_verify on;

            location / {
                proxy_pass http://localhost:7174;
                add_header Access-Control-Allow-Origin *;
                add_header Access-Control-Allow-Headers *;
                if ($request_method = OPTIONS ) {
   		return 200;
}
                proxy_buffering on;
                proxy_set_header Host $arg_host;
                proxy_ssl_server_name on;
                proxy_set_header X-Forwarded-For "";
                proxy_set_header CF-Connecting-IP "";
                proxy_hide_header "alt-svc";
                sendfile on;
                sendfile_max_chunk 512k;
                tcp_nopush on;
                aio threads=default;
                aio_write on;
                directio 2m;
                proxy_hide_header Cache-Control;
                proxy_hide_header etag;
                proxy_http_version 1.1;
                proxy_set_header Connection keep-alive;
                proxy_max_temp_file_size 0;
        }
}

server {
  listen 80;
  listen [::]:80;
  server_name changethis;
  return 301 https//changethis$request_uri;
  }
```