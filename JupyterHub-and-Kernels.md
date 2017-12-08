# JupyterHub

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

which jupyterhub
sudo /home/.../anaconda3/envs/jh3/bin/jupyterhub -f ./jupyterhub_config.py
```

# How to add new kernel to conda enviroment
## Adding py2 kernel to py3 conda env

http://ipython.readthedocs.io/en/latest/install/kernel_install.html#kernels-for-python-2-and-3

https://github.com/jupyter/jupyter/issues/278

```bash
source activate <jh_py3_env>
jupyter-kernelspec list  # list kernels
sudo apt install python-pip  # install pip2
pip2 install --upgrade pip  # upgrade pip2
# now we can install with pip2 by using python2 -m pip
python2 -m pip install ipykernel
# install the python 2kernelspec system-wide. Add --user to install it just for you
python2 -m ipykernel install
# python2 -m ipykernel install --user
jupyter-kernelspec list
```

## R kernel

### R pre-requisites
```
sudo apt-get update && \
    sudo apt-get install -y --no-install-recommends \
    fonts-dejavu \
    gfortran \
    gcc && sudo apt-get clean
```
### Install r essentials with Anaconda
https://www.anaconda.com/developer-blog/jupyter-and-conda-r/

```
source activate <jh3>
conda install -c r r-essentials
```



You can add the R channel to your defaults with: https://github.com/jupyterhub/jupyterhub/issues/899#issuecomment-266996838

```
conda config --add channels r
```

### Get latest R from cran
https://www.digitalocean.com/community/tutorials/how-to-install-r-on-ubuntu-16-04-2

To check R version: `R --version`

To start R on console: `sudo -i R`

### Install ir kernel

https://irkernel.github.io/installation/#source-panel

### Notes:
https://stackoverflow.com/questions/20923209/problems-installing-the-devtools-package --> solved problem by installing `devtools` during R kernel installation


There was an error due to libxrender1 and `sudo apt-get install libxrender1` solved the problem (https://github.com/jupyter/docker-stacks/issues/54).