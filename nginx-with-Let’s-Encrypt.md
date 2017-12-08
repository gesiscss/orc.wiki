# nginx
`sudo apt-get install nginx`

## Logs
```
tail -f /var/log/nginx/error.log
journalctl -u nginx.service --follow
```
## Test nginx
```
sudo nginx -t
service nginx configtest
sudo systemctl restart nginx
```

# Let’s Encrypt
Better always first read certbot documentation. It is updated frequently:

- https://certbot.eff.org/all-instructions/#ubuntu-16-04-xenial-nginx
- https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04

NOTE: This documentation is for nginx version >= 1.13.6:
```
cd /etc/nginx/conf.d
sudo vim default.conf
# replace `server_name localhost;` with `server_name notebooks.gesis.org;`. then save and exit.

sudo certbot --nginx certonly -d notebooks.gesis.org
# COPY necessaray lines from the output of certbot to use in nginx conf file

sudo vim default.conf
# UNDO: replace `server_name localhost;` with `server_name notebooks.gesis.org;`.
```

For high-quality SSL configuration, we also generate Diffie-Helman parameters. This can take a few minutes:
```
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 4096

# add this line in your nginx conf file in server block
ssl_dhparam /etc/ssl/certs/dhparam.pem;

sudo nginx -t
sudo systemctl restart nginx
```

## Auto renew every monday:

`sudo crontab -e`:
```
MAILTO=x.y@gesis.org
# ssl/https certificate renewal - letsencrypt
30 2 * * 1 /usr/bin/certbot renew
```

## Example nginx conf:

http://jupyterhub.readthedocs.io/en/latest/reference/config-examples.html#using-a-reverse-proxy

[nginx with Let’s Encrypt as reverse proxy for jupyterhub](https://github.com/gesiscss/ilcm/blob/master/nginx/ilcm_k8s.conf)

[nginx conf for Shibboleth FastCGI](https://github.com/gesiscss/ilcm/wiki/Shibboleth-with-nginx#configuration)