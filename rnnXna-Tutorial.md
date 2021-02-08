# Introduction

# Installation
Installation of the rnnXna can be achieved by using Anaconda or miniconda environment manager. The user is only required to have Anaconda installed (see the manual for [Anaconda or Miniconda](https://conda.io/docs/user-guide/install/linux.html) installation steps), which will efficiently manage all dependencies required for tool. rnnXna requires python 3.6 or later versions, hence we highly recommend our users to run it in a separate environment with python 3.6 or later to avoid potential conflicts with previous python versions.

Once conda is set up, the user can install rnnXna simply by:

```shell
## create environment for python 3.8 as example 
conda create -n py38 python=3.8
 
## activate the new environment 
source activate py38

## install rnnXna
conda install -c gabaldonlab rnnXna
```

Creating new environment is optional if you already have a running environment that can be used.
To check if the installation was successful, simply type ```rnnXna -h``` which should print the help page of the tool.

## Using GPU
If GPU is available on your machine and you want to use a hardware accelerator, you can use GPU package instead.
Simply run the following command and it will use the gpu backend instead.  
```
## install rnnXna-gpu
conda install -c gabaldonlab rnnXna-gpu
## Once installed you can run rnnXna with the --gpu option
rnnXna train --gpu [other arguments] 
```
There is no different between the two version functionality, only the gpu dependency are installed in the later case.
If you already installed rnnXna and you want to use the gpu option, you can instead just run :
```
## install tensorflow-gpu
conda install  tensorflow-gpu
```
which will replace the installed tensorflow with a gpu version.
You might need to make sure that your gpu is supported and the required driver and software are installed. Please refer to [Troubleshooting page](https://github.com/Gabaldonlab/rnnXna/wiki/Troubleshooting) if you have problem using GPU as hardware accelerator.
## Examples

# Run rnnXna on Google Colab/TPU


# References
