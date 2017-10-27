# Shibboleth SP with FastCGI Support

https://wiki.shibboleth.net/confluence/display/SHIB2/Integrating+Nginx+and+a+Shibboleth+SP+with+FastCGI

https://github.com/nginx-shib/nginx-http-shibboleth

Most important links:
- https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/CONFIG.rst
- https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/
- https://wiki.aai.dfn.de/de:shibsp
- https://www.aai.dfn.de/dokumentation/service-provider/konfiguration/
- https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPShibbolethXML

## Installation and Configuration
```
sudo apt-get install shibboleth-sp2-common shibboleth-sp2-schemas shibboleth-sp2-utils

# Service provider credential files
# sudo shib-keygen  - we have to get certificates from DFN
# # writing new private key to '/etc/shibboleth/sp-key.pem'
cd /etc/shibboleth
sudo openssl req -newkey rsa:2048 -sha256 -keyout key.pem -nodes -out request.pem -subj '/C=DE/ST=Baden-Wuerttemberg/L=Mannheim/O=GESIS - Leibniz-Institut fuer Sozialwissenschaften e.V./OU=CSS/CN=notebooks-test.gesis.org'
# TODO next steps (http://intranet.gesis.intra/edv/Seiten/GESIS-CA.aspx)
sudo ln -s cert-9294370318773125547423868721.pem sp-cert.pem
sudo ln -s key.pem sp-key.pem

# Service provider conf files
cd /etc/shibboleth
sudo mv shibboleth2.xml shibboleth2.xml.backup
sudo mv attribute-map.xml attribute-map.xml.backup
# https://github.com/gesiscss/ilcm/blob/dev/deployment/shibboleth/shibboleth2.xml
sudo ln -s /home/.../ilcm/deployment/shibboleth/shibboleth2_test.xml shibboleth2.xml
# https://github.com/gesiscss/ilcm/blob/dev/deployment/shibboleth/attribute-map.xml
sudo ln -s /home/.../ilcm/deployment/shibboleth/attribute-map_test.xml attribute-map.xml
sudo wget --no-check-certificate https://www.aai.dfn.de/fileadmin/metadata/dfn-aai.pem
sudo wget https://www.aai.dfn.de/fileadmin/metadata/dfn-aai.g2.pem

# Create log folder
sudo mkdir /var/log/shibboleth
```

```
sudo systemctl restart shibd.service 
sudo shibd -t
```

### Shibboleth FastCGI authorizer and responder services
[Some info](https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPFastCGIConfig)

`cd /etc/systemd/system`

`sudo vim shibauthorizer.socket`:

```
[Unit]
Description=Shibboleth FastCGI Authorizer socket

[Socket]
ListenStream=/var/run/shibboleth/shibauthorizer.sock
SocketUser=_shibd
SocketGroup=_shibd
SocketMode=0666

[Install]
WantedBy=sockets.target
```

`sudo vim shibresponder.socket`:

```
[Unit]
Description=Shibboleth FastCGI Responder socket

[Socket]
ListenStream=/var/run/shibboleth/shibresponder.sock
SocketUser=_shibd
SocketGroup=_shibd
SocketMode=0666

[Install]
WantedBy=sockets.target
```

`sudo vim shibauthorizer.service`:

```
[Unit]
Description=Shibboleth FastCGI Authorizer
After=network.target shibd.service
Wants=shibd.service
Requires=shibauthorizer.socket

[Service]
User=_shibd
Group=_shibd
WorkingDirectory=/etc/shibboleth
ExecStart=/usr/lib/x86_64-linux-gnu/shibboleth/shibauthorizer
StandardInput=socket

[Install]
WantedBy=multi-user.target
```

`sudo vim shibresponder.service`:

```
[Unit]
Description=Shibboleth FastCGI Responder
After=network.target shibd.service
Wants=shibd.service
Requires=shibresponder.socket

[Service]
User=_shibd
Group=_shibd
WorkingDirectory=/etc/shibboleth
ExecStart=/usr/lib/x86_64-linux-gnu/shibboleth/shibresponder
StandardInput=socket

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl enable shibauthorizer.socket shibauthorizer.service shibresponder.socket shibresponder.service
sudo systemctl start shibauthorizer.socket shibauthorizer.service shibresponder.socket shibresponder.service
```

```
sudo systemctl restart shibauthorizer.service shibauthorizer.socket shibd.service shibresponder.service shibresponder.socket
sudo shibd -t
```

## Shibboleth logs
```
sudo systemctl status shibd.service
journalctl -u shibd.service
...
journalctl -u shibauthorizer.service
journalctl -u shibauthorizer.service --follow
journalctl -xn  #  to get detailed log!

cd /var/log/shibboleth
```

## Test shibboleth

https://www.switch.ch/aai/docs/shibboleth/SWITCH/2.5/sp/deployment/?os=ubuntu

`sudo shibd -t`

## Shibboleth directories

- /etc/shibboleth -> Configuration directory of Shibboleth. The main configuration file is shibboleth2.xml. 
- /var/log/shibboleth -> Log directory where logs are written to. The most important log file is the shibd.log file that should be consulted in case of problems. 
- /var/run/shibboleth -> Runtime directory where process ID and socket files are stored. 
- /var/cache/shibboleth -> Cache directory where metadata backup and CRL files are stored. 
- /etc/init.d -> Init script directory where the startup script for the shibd daemon is stored. 

# nginx
https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/

## Installation

`cd /etc/apt/sources.list.d/`

`sudo vim nginx.list`:

```
deb http://nginx.org/packages/ubuntu/ xenial nginx
deb-src http://nginx.org/packages/ubuntu/ xenial nginx
deb http://nginx.org/packages/mainline/ubuntu/ xenial nginx
deb-src http://nginx.org/packages/mainline/ubuntu/ xenial nginx
```

```
cd ~
curl -OL "http://nginx.org/keys/nginx_signing.key"
sudo apt-key add nginx_signing.key
sudo apt-get update
# sudo apt-get install -t xenial nginx=1.13.*
sudo apt-get install -t xenial nginx
nginx -v
```

`cd /etc/apt/preferences.d`

`sudo vim nginx`:

```
Package: nginx
Pin: release o=nginx
Pin-Priority: 600
```

```
cd ~
sudo apt-get install build-essential fakeroot
# go to pkg-oss web site and download the latest version
wget http://hg.nginx.org/pkg-oss/archive/tip.tar.gz
tar -xzvf tip.tar.gz
cd pkg-oss-6abe647cb47e/  # resulting folder may have different name

nginx -v  # -> 1.13.6
sudo su
sudo ./build_module.sh -v 1.13.6 https://github.com/nginx-shib/nginx-http-shibboleth.git  # there may be a newer version of nginx, so first do `nginx -v`
mv /root/debuild /root/shibboleth-mod-nginx
sudo ./build_module.sh -v 1.13.6 https://github.com/openresty/headers-more-nginx-module.git
mv /root/debuild /root/headers-more-mod-nginx
CTRL+D  # back to sudo user
cd ~
sudo cp /root/shibboleth-mod-nginx/nginx-module-shibboleth_1.13.6_amd64.deb .
sudo cp /root/headers-more-mod-nginx/nginx-module-headersmore_1.13.6_amd64.deb .
sudo dpkg -i nginx-module-shibboleth_1.13.6_amd64.deb nginx-module-headersmore_1.13.6_amd64.deb
```

`ls -alh /etc/nginx/modules/`:
```
ngx_http_headers_more_filter_module-debug.so
ngx_http_headers_more_filter_module.so
ngx_http_shibboleth_module-debug.so
ngx_http_shibboleth_module.so
```

```
cd /etc/nginx
sudo ln -s /home/.../ilcm/deployment/nginx/includes/shib_clear_headers shib_clear_headers
sudo ln -s /home/.../ilcm/deployment/nginx/includes/shib_fastcgi_params shib_fastcgi_params

# `sudo vim /etc/nginx/shib_fastcgi_params`: https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/includes/shib_fastcgi_params
# `sudo vim /etc/nginx/shib_clear_headers`: https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/includes/shib_clear_headers
```

## Let’s Encrypt

https://github.com/gesiscss/ilcm/wiki/nginx-with-Let%E2%80%99s-Encrypt#lets-encrypt

## Configuration
`sudo vim /etc/nginx/nginx.conf`:

```
# add to beginning of file
load_module modules/ngx_http_shibboleth_module.so;
load_module modules/ngx_http_headers_more_filter_module.so;
```
Once conf file is ready:
```
cd /etc/nginx/conf.d
sudo ln -s /home/.../ilcm/deployment/nginx/jhub_nginx_test.conf jhub_test.conf
sudo nginx -t
# if there is error saying that port 80 is already in use
# check what is using that port and kill the process
# sudo netstat -pan | grep ":80"
sudo systemctl restart nginx
```

[Dev nginx conf](https://github.com/gesiscss/ilcm/blob/dev/deployment/nginx/jhub_nginx.conf)

[Dev nginx test conf](https://github.com/gesiscss/ilcm/blob/dev/deployment/nginx/jhub_nginx_test.conf)

# Restart and test both
```
sudo systemctl restart shibauthorizer.service shibauthorizer.socket shibd.service shibresponder.service shibresponder.socket nginx
sudo shibd -t
sudo nginx -t
```
