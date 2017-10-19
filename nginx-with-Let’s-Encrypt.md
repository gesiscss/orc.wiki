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
```
# this docu is for nginx version >= 1.13.6
cd /etc/nginx/conf.d
sudo vim default
# replace server_name localhost; with server_name notebooks.gesis.org;
sudo certbot --nginx certonly -d notebooks.gesis.org
# COPY necessray lines! --> ex: /etc/nginx/jhub_test_conf.conf
sudo vim default
# UNDO replace server_name localhost; with server_name notebooks.gesis.org;
```

For high-quality SSL configuration, we also generate Diffie-Helman parameters. This can take a few minutes:
```
openssl dhparam -out /etc/ssl/certs/dhparam.pem 4096
sudo vim # your nginx conf file -> ex: /etc/nginx/jhub_test_conf.conf
# add this line in sever block
sudo ssl_dhparam /etc/ssl/certs/dhparam.pem;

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

[nginx with Let’s Encrypt as reverse proxy for jupyterhub](https://github.com/gesiscss/ilcm/blob/6e53966e345dedd3ab752e47dfbf7ae57012e041/deployment/nginx/jhub_nginx.conf)

Once conf file is ready:
```
cd /etc/nginx/sites-available
sudo ln -s /home/.../ilcm/deployment/nginx/jhub_nginx.conf jhub
cd /etc/nginx/sites-enabled
sudo ln -s ../sites-available/jhub jhub
```

[nginx conf for Shibboleth FastCGI](Shibboleth-with-nginx#configuration)