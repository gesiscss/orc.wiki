```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get autoremove
sudo apt-get autoclean
sudo apt-get install htop git
```

# conda installation
```
cd ~
# https://www.anaconda.com/download/#linux
wget "https://repo.continuum.io/archive/Anaconda3-5.0.0.1-Linux-x86_64.sh"
bash Anaconda3-5.0.0.1-Linux-x86_64.sh 
bash
conda update conda -y
conda upgrade --all -y
```
## Create a conda env
```
tmux new -s jh3

conda create --name jh3 -y
source activate jh3
```

## jupyterhub installation
```
sudo apt-get install python3-pip
sudo apt-get install npm nodejs-legacy
sudo npm install -g configurable-http-proxy
configurable-http-proxy
# if there is error:  tornado.httpclient.HTTPError: HTTP 403: Forbidden
# solution: https://github.com/jupyterhub/jupyterhub/issues/1377
# This probably means that there is a configurable-http-proxy instance still running with an older API token. Try shutting down the hub and check if there are any:
# ps aux | grep configurable-http-proxy
# If there are, shut them down and try launching jupyterhub again.

conda install -c conda-forge jupyterhub  # installs jupyterhub and proxy
conda install notebook  # needed if running the notebook servers locally
sudo pip3 install jupyterhub
sudo pip3 install --upgrade notebook
conda upgrade --all
```

## How to run jupyter hub
```
# tmux ls
# tmux a -t jhub
cd /home/.../ilcm/jhub
# pip install -U -r requirements.txt
# jupyterhub --generate-config
sudo /home/.../anaconda3/envs/jh3/bin/jupyterhub -f ./jupyterhub_config.py
```

## Some links
- http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html
- http://docs.aws.amazon.com/mxnet/latest/dg/setup-jupyter-configure-server.html
- http://docs.aws.amazon.com/mxnet/latest:8443/dg/setup-jupyter-configure-client-linux.html
- http://docs.aws.amazon.com/mxnet/latest/dg/setup-jupyter-login.html

- https://github.com/jupyterhub/jupyterhub/wiki/Deploying-JupyterHub-on-AWS
- https://docs.docker.com/cs-engine/1.12/#install-on-ubuntu-1404-lts-or-1604-lts