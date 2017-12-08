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

https://conda.io/docs/user-guide/install/index.html

```
conda update conda -y
conda upgrade --all -y
```
## Create a conda env
```
conda create --name <venv_name> -y
# or with defining python version
conda create --name <venv_name> python=3.6 -y
source activate <venv_name>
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