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

[nginx with Let’s Encrypt as reverse proxy for jupyterhub](https://github.com/gesiscss/ilcm/blob/b5b3a597cfad203fc5b5d5b25d95915b00d04382/deployment/jhub_nginx.conf)

Once conf file is ready, first `git pull`:
```
cd /etc/nginx/sites-available
sudo ln -s /home/.../ilcm/deployment/nginx/jhub_nginx.conf jhub
cd /etc/nginx/sites-enabled
sudo ln -s ../sites-available/jhub jhub
```

[nginx conf for Shibboleth FastCGI](Shibboleth-with-nginx#configuration)