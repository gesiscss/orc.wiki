# nginx
`sudo apt-get install nginx`

## Logs
```
tail -f /var/log/nginx/error.log
journalctl -u nginx.service --follow
```

# Let’s Encrypt
Better always first read certbot documentation. It is updated frequently:

- https://certbot.eff.org/all-instructions/#ubuntu-16-04-xenial-nginx
- https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
```
cd /etc/nginx/sites-available
sudo vim default
replace server_name _; with server_name notebooks.gesis.org;
sudo certbot --nginx -d notebooks.gesis.org
# certbot edits default config file!
sudo vim /etc/nginx/sites-available/default
```

For high-quality SSL configuration, we also generate Diffie-Helman parameters. This can take a few minutes:
```
openssl dhparam -out /etc/ssl/certs/dhparam.pem 4096
sudo vim /etc/nginx/sites-available/default
# add this line in sever block
ssl_dhparam /etc/ssl/certs/dhparam.pem;

sudo nginx -t
sudo systemctl restart nginx
```

Auto renew every monday:
```
sudo crontab -e
# add
MAILTO=kenan.erdogan@gesis.org
# ssl/https certificate renewal - letsencrypt
30 2 * * 1 /usr/bin/certbot renew
```

Example conf:

http://jupyterhub.readthedocs.io/en/latest/reference/config-examples.html

```
# top-level http config for websocket headers
# If Upgrade is defined, Connection = upgrade
# If Upgrade is empty, Connection = close
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# HTTP server to redirect all 80 traffic to SSL/HTTPS
server {
    listen 80;
    server_name notebooks.gesis.org;

    # Tell all requests to port 80 to be 302 redirected to HTTPS
    return 302 https://$host$request_uri;
}

# HTTPS server to handle JupyterHub
server {
    listen 443;
    ssl on;

    server_name notebooks.gesis.org;

    ssl_certificate /etc/letsencrypt/live/notebooks.gesis.org/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/notebooks.gesis.org/privkey.pem; # managed by Certbot
    #include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot

    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_stapling on;
    ssl_stapling_verify on;
    add_header Strict-Transport-Security max-age=15768000;

    # Managing literal requests to the JupyterHub front end
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # websocket headers
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }

    # Managing requests to verify letsencrypt host
#    location ~ /.well-known {
#        allow all;
#    }
}
```