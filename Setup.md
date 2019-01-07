## Setup the environment manager on Windows
[Git](https://git-scm.com/downloads) is a Source Code Manager that allows team development and version control.
* Download Git for Windows
* Install Git

[VirtualBox](https://www.virtualbox.org/) is a Virtualization software that allows to run a Linux distribution as a software on our windows machine.
* Download VirtualBox
* Install VirtualBox

[Vagrant](https://www.vagrantup.com/) is a Virtual Machine Manager that allows to run Linux without graphic interface and communicate with it via Command Line Interface and ssh.
* Download Vagrant
* Install Vagrant

Install and run a virtual machine with Linux using Vagrant
* open the terminal (GIT bash)
```
cd Documents
mkdir Vagrant
cd Vagrant
vagrant init ubuntu/bionic64
vagrant up
```

Move inside the Linux virtual machine
```
vagrant ssh
```

Some Notes about Vagrant controls
* Launch the virtual machine
```
vagrant up
```
* Enter Linux
```
vagrant ssh
```
* Exit Linux
```
CRTL+D
```
* Stop the virtual machine
```
vagrant halt
```

Please note that the folder on windows that contain the Vagrantfile (```~/Documents/Vagrant/```) is shared with Linux virtual machine (```/vagrant/```). It is suggested to work in that folder if we want to be able to edit your files from both OS.

We can also share another folder (for example our storage server) with Linux by editing the Vagrantfile and adding the following line
```
# in Vagrantfile
# mount windows G: drive in Linux
config.vm.synced_folder "g:", "/mnt/G", type: "nfs"
```
We can also specify a cap of memory and cpus for the virtual machine by editing the Vagrantfile
```
# in Vagrantfile
# Setup memory and cpu cap
config.vm.provider "virtualbox" do |vb|
  vb.memory = 100000
  vb.cpus = 20
end
```

Now we can enter Linux virtual machine and follow the instructions of "Setup the environment manager on Linux" section.

## Setup the environment manager on Linux
[Miniconda](https://conda.io/miniconda.html) Is a tool to manage environment. It allows us to install software from a "recipe" that ensure which version of the software will be use.

* Install Miniconda
```sh
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sudo bash Miniconda3-latest-Linux-x86_64.sh
```
* accept the licence
press ```ENTER``` to display the licence, press ```SPACE``` to jump to the end, enter ```yes``` to accept the licence
* choose where miniconda will be installed
```
/opt/conda
```
* modify the PATH

enter ```yes```
* open a new terminal
* create an environment for snakemake
```
conda create --name snake -c bioconda -c conda-forge snakemake-minimal graphviz pandas
```
enter ```y``` to confirm the creation of the environment
* modify .bashrc
```
vim .bashrc
```
press ```insert```, and modify the last lines as follow
```
# added by Miniconda3 installer
# export PATH="/opt/conda/bin:$PATH"
# activate conda and snakemake environment by default
. /opt/conda/etc/profile.d/conda.sh
conda activate snake
```
save modification by pressing ```ESC```, ```:x```, ```ENTER```
* remove the installer
```
rm Miniconda3-latest-Linux-x86_64.sh
```
* Open a new terminal

Next: [Setup the project](Project)
