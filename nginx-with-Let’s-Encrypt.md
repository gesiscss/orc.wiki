# nginx
`sudo apt-get install nginx`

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

sudo crontab -e
# add
MAILTO=kenan.erdogan@gesis.org
# ssl/https certificate renewal - letsencrypt
30 2 * * 1 /usr/bin/certbot renew
```