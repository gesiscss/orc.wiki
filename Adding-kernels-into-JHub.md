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