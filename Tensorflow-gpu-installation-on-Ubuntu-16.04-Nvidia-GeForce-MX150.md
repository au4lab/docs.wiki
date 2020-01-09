# Tensorflow GPU install on ubuntu 16.04 
## Step 0: Noveau drivers     
Before you begin, you may need to disable the opensource ubuntu NVIDIA driver called nouveau.

Create a file: /etc/modprobe.d/nouveau-blacklist.conf e.g. by
```
sudo touch /etc/modprobe.d/nouveau-blacklist.conf
```
Put the following in the above file...
```
blacklist nouveau
options nouveau modeset=0
```
Regenerate the kernel initramfs
```
sudo update-initramfs -u
```
reboot system
```
sudo reboot
```
On reboot, verify that noveau drivers are not loaded
```
lsmod | grep nouveau
```
If nouveau driver(s) are still loaded do not proceed with the installation guide and troubleshoot why it's still loade
## Step 1: Install CUDA
Install gnupg-curl
```
sudo apt-get install gnupg-curl
```
### Add NVIDIA package repositories and HTTPS support for apt-key

Download drivers
```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_10.0.130-1_amd64.deb
```
Download key to allow installation 
```
sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
```
Install actual package
```
sudo dpkg -i cuda-repo-ubuntu1604_10.0.130-1_amd64.deb
```
Make update
```
sudo apt-get update
```
Add nvidia-machine-learning repositories
```
wget http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1604/x86_64/nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb
```
Install the package
```
sudo apt install ./nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb
```
Make update
```
sudo apt-get update
```
### Install NVIDIA driver
Issue with driver install requires creating /usr/lib/nvidia
```
sudo mkdir /usr/lib/nvidia
```
Install necessary driver
```
sudo apt-get install --no-install-recommends nvidia-418
```
Reboot. Check that GPUs are visible using the command: nvidia-smi
### Install development and runtime libraries (~4GB)
```
sudo apt-get install --no-install-recommends \
    cuda-10-0 \
    libcudnn7=7.6.2.24-1+cuda10.0  \
    libcudnn7-dev=7.6.2.24-1+cuda10.0
```

### Install TensorRT. Requires that libcudnn7 is installed above.
```sudo apt-get install -y --no-install-recommends libnvinfer5=5.1.5-1+cuda10.0 \`
    `libnvinfer-dev=5.1.5-1+cuda10.0```

## Step 2: Install tensorflow-gpu
### Install the Python development environment on your system
> Requires Python > 3.4 and pip >= 19.0
Install Python, the pip package manager, and Virtualenv: 
```
sudo apt update
sudo apt install python3-dev python3-pip
sudo pip3 install -U virtualenv  # system-wide install
```
### Create a virtual environment (recommended)
Create a new virtual environment by choosing a Python interpreter and making a ./venv directory to hold it: 
```
virtualenv --system-site-packages -p python3 ./venv
```
Activate the virtual environment using a shell-specific command: 
```
source ./venv/bin/activate  # sh, bash, ksh, or zsh
```
When virtualenv is active, your shell prompt is prefixed with (venv).

Install packages within a virtual environment without affecting the host system setup. Start by upgrading pip: 
```
pip install --upgrade pip
pip list  # show packages installed within the virtual environment
```

And to exit virtualenv later: 
```
deactivate  # don't exit until you're done using TensorFlow
```

### Install the TensorFlow pip package
```
pip install --upgrade tensorflow-gpu
```
Verify the install:
```
python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"
```



