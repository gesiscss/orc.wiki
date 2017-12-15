# nginx and Shibboleth SP with FastCGI Support

Sources:
- https://wiki.shibboleth.net/confluence/display/SHIB2/Integrating+Nginx+and+a+Shibboleth+SP+with+FastCGI
- https://github.com/nginx-shib/nginx-http-shibboleth
- https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/CONFIG.rst
- https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/
- https://www.switch.ch/aai/docs/shibboleth/SWITCH/2.5/sp/deployment/?os=ubuntu
- https://wiki.aai.dfn.de/de:shibsp
- https://www.aai.dfn.de/dokumentation/service-provider/konfiguration/
- https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPShibbolethXML

## Versions

Implementation of this documentation is done on:

- OS: Ubuntu 16.04.3 LTS
- nginx:1.13.6
- Shibboleth SP: 2.5.3

## Installation and Configuration

Sources:
- https://www.switch.ch/aai/docs/shibboleth/SWITCH/2.5/sp/deployment/?os=ubuntu
- http://intranet.gesis.intra/edv/Seiten/GESIS-CA.aspx

```
sudo apt-get install shibboleth-sp2-common \
    shibboleth-sp2-schemas \
    shibboleth-sp2-utils

# Service provider credential files
# sudo shib-keygen  - we have to get certificates from DFN
cd /etc/shibboleth
sudo openssl req \
    -newkey rsa:2048 \
    -sha256 \
    -keyout key.pem \
    -nodes \
    -out request.pem \
    -subj '/C=DE/ST=Baden-Wuerttemberg/L=Mannheim/O=GESIS - Leibniz-Institut fuer Sozialwissenschaften e.V./OU=CSS/CN=notebooks-test.gesis.org'
# For next steps, folow: http://intranet.gesis.intra/edv/Seiten/GESIS-CA.aspx
# in ilcm project, obtained certificates are stored in ilcm repo in ingored directory
sudo cp ~/ilcm/shibboleth/notebooks-test_gesis_org/cert-9294370318773125547423868721.pem sp-cert.pem
sudo cp ~/ilcm/shibboleth/notebooks-test_gesis_org/key.pem  sp-key.pem

# Clone ilcm project
cd ~
git clone git@github.com:gesiscss/ilcm.git

# Service provider conf files
cd /etc/shibboleth
sudo mv shibboleth2.xml shibboleth2.xml.backup
sudo mv attribute-map.xml attribute-map.xml.backup
sudo cp ~/ilcm/shibboleth/conf/shibboleth2_test.xml shibboleth2.xml
sudo cp ~/ilcm/shibboleth/conf/attribute-map_test.xml  attribute-map.xml
sudo wget --no-check-certificate https://www.aai.dfn.de/fileadmin/metadata/dfn-aai.pem
sudo wget --no-check-certificate https://www.aai.dfn.de/fileadmin/metadata/dfn-aai.g2.pem

# Create log folder
sudo mkdir /var/log/shibboleth
```

### Shibboleth FastCGI authorizer and responder services
[Some info about Shibboleth FastCGI authorizer and responder](https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPFastCGIConfig)

Source of service files: https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/

```
cd /etc/systemd/system
sudo cp ~/ilcm/shibboleth/systemd/shibauthorizer.socket shibauthorizer.socket
sudo cp ~/ilcm/shibboleth/systemd/shibauthorizer.service shibauthorizer.service
sudo cp ~/ilcm/shibboleth/systemd/shibresponder.socket shibresponder.socket
sudo cp ~/ilcm/shibboleth/systemd/shibresponder.service shibresponder.service

sudo systemctl enable shibauthorizer.socket shibauthorizer.service shibresponder.socket shibresponder.service
sudo systemctl start shibauthorizer.socket shibauthorizer.service shibresponder.socket shibresponder.service
```

Restart all shibboleth services and test shibboleth SP:
```
sudo systemctl restart shibauthorizer.service shibauthorizer.socket shibd.service shibresponder.service shibresponder.socket
# Run this command and fix errors if there are any. Repeat it until you get no more errors.
sudo shibd -t
```

## Shibboleth logs
```
sudo systemctl status shibd.service
sudo journalctl -u shibd.service --follow
sudo journalctl -u shibauthorizer.service --follow
sudo journalctl -u shibresponder.service --follow
sudo journalctl -xn  #  to get detailed log

# There are also logs here
cd /var/log/shibboleth
```


## Shibboleth directories

- /etc/shibboleth -> Configuration directory of Shibboleth. The main configuration file is shibboleth2.xml.
- /var/log/shibboleth -> Log directory where logs are written to. The most important log file is the shibd.log file that should be consulted in case of problems.
- /var/run/shibboleth -> Runtime directory where process ID and socket files are stored.
- /var/cache/shibboleth -> Cache directory where metadata backup and CRL files are stored.
- /etc/init.d -> Init script directory where the startup script for the shibd daemon is stored.

# nginx

## Installation

Source to install required version of nginx and installing required modules to allow nginx to work with Shibboleth: https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/

`cd /etc/apt/sources.list.d/`

`sudo vim nginx.list`:

```
# add following lines into the file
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
sudo apt-get install -t xenial nginx=1.13.*
```

`cd /etc/apt/preferences.d`

`sudo vim nginx`:

```
# add following lines into the file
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
# check if you have these files listed
ngx_http_headers_more_filter_module-debug.so
ngx_http_headers_more_filter_module.so
ngx_http_shibboleth_module-debug.so
ngx_http_shibboleth_module.so
```

```
cd /etc/nginx
sudo wget https://raw.githubusercontent.com/nginx-shib/nginx-http-shibboleth/master/includes/shib_clear_headers
sudo wget https://raw.githubusercontent.com/nginx-shib/nginx-http-shibboleth/master/includes/shib_fastcgi_params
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
sudo ln -s ~/ilcm/nginx/jhub_nginx_test.conf jhub_test.conf
# sudo cp ~/ilcm/nginx/jhub_nginx_test_docker.conf jhub_nginx_test_docker.conf
sudo nginx -t
# if there is error saying that port 80 is already in use
# check what is using that port and kill the process
# sudo netstat -pan | grep ":80"
sudo systemctl restart nginx
```

[Dev nginx conf](https://github.com/gesiscss/ilcm/blob/dev/nginx/jhub_nginx.conf)

[Dev nginx test conf](https://github.com/gesiscss/ilcm/blob/dev/nginx/jhub_nginx_test.conf)

# Restart nginx and all shibboleth services and test them
```
sudo systemctl restart nginx \
    shibauthorizer.service shibauthorizer.socket \
    shibd.service shibresponder.service shibresponder.socket
sudo shibd -t && \
    sudo nginx -t
```