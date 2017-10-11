# Shibboleth SP with FastCGI Support

https://wiki.shibboleth.net/confluence/display/SHIB2/Integrating+Nginx+and+a+Shibboleth+SP+with+FastCGI

https://github.com/nginx-shib/nginx-http-shibboleth

Most important links:
- https://github.com/nginx-shib/nginx-http-shibboleth/blob/master/CONFIG.rst
- https://www.tcg.stanford.edu/2017/09/using-shibboleth-with-nginx/

## Installation:
```
sudo apt-get install shibboleth-sp2-common shibboleth-sp2-schemas shibboleth-sp2-utils
sudo shib-keygen
# writing new private key to '/etc/shibboleth/sp-key.pem'
cd /etc/shibboleth
# backup
sudo mv shibboleth2.xml shibboleth2.xml.backup
sudo mv attribute-map.xml attribute-map.xml.backup
# get new files
sudo wget https://uit.stanford.edu/sites/default/files/2017/02/07/attribute-map.xml
sudo wget ```https://uit.stanford.edu/sites/default/files/2016/03/15/shibboleth2_0.xml
sudo mv shibboleth2_0.xml shibboleth2.xml
# TODO Replace PROVIDERID, EMAIL, SSLCERT, SSLKEY placeholders in shibboleth2.xml with the actual values for entity id of your service provider (https://hostname.stanford.edu/shibboleth), your email contact and the names sp-key.pem and sp-cert.pem.
# TODO link these files from git repo
# TODO put github links of updated these files
```

## Shibboleth FastCGI authorizer and responder services

`cd /etc/systemd/system`

`sudo vim shibauthorizer.socket`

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

`sudo vim shibresponder.socket`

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

`sudo vim shibauthorizer.service`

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

`sudo vim shibresponder.service`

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

journalctl -u shibauthorizer.service
journalctl -u shibauthorizer.service --follow
journalctl -xn  #  to get detailed log!
```

# nginx

## Installation

## COnfiguration