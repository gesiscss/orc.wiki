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

## tmux
```
tmux new -s jhub
tmux a -t jhub
```