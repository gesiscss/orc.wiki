# Server setup

```
sudo apt-get update && \
sudo apt-get upgrade -y && \
sudo apt-get dist-upgrade -y && \
sudo apt-get autoremove -y && \
sudo apt-get autoclean -y && \
sudo apt-get install htop git -y
```

## Show full hostname and git branch name on the Linux prompt in color
https://git.gesis.org/WikiWho/wikiwho_api/wikis/server#show-full-hostname-and-git-branch-name-on-the-linux-prompt-in-color

# Conda

## Installation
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
conda create --name jh3 -y
source activate jh3
pip3 install --upgrade pip
pip install --upgrade pip
```

## Configure git
https://help.github.com/articles/connecting-to-github-with-ssh/
```
ls -al ~/.ssh
ssh-keygen -t rsa -b 4096 -C "xxx.xxx@gesis.org"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
# copy it to github or gitlab to deploy keys
```

# tmux
```
tmux new -s jhub
tmux a -t jhub
```

# Jupyterhub

## Installation

http://jupyterhub.readthedocs.io/en/latest/installation-guide.html

```
sudo apt-get install python3-pip -y
sudo apt-get install npm nodejs-legacy -y
sudo npm install -g configurable-http-proxy -y
configurable-http-proxy
# if there is error:  tornado.httpclient.HTTPError: HTTP 403: Forbidden
# solution: https://github.com/jupyterhub/jupyterhub/issues/1377
# This probably means that there is a configurable-http-proxy instance still running with an older API token. Try shutting down the hub and check if there are any:
# ps aux | grep configurable-http-proxy
# If there are, shut them down and try launching jupyterhub again.

conda install -c conda-forge jupyterhub -y  # installs jupyterhub and proxy
conda install notebook -y  # needed if running the notebook servers locally
sudo pip3 install jupyterhub
sudo pip3 install --upgrade notebook
```

## How to run
```
# tmux ls
# tmux a -t jhub
cd ~
git clone git@github.com:gesiscss/ilcm.git
cd ilcm/jhub
# source activate <conda_env_name>
# which jupyterhub
# pip install -U -r requirements.txt
# jupyterhub --generate-config
pip install -U -r ../requirements.txt
sudo /home/.../anaconda3/envs/jh3/bin/jupyterhub -f ./jupyterhub_config.py
```