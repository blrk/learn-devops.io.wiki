### Setup Vagrant on Ubuntu 18:04 or 20:04
* Vagrant is a tool for building and managing virtual machine environments via the command line. 
* VMs are provisioned on top of VirtualBox, VMware,or cloud(AWS)
* Works in other virtualization software providers.
* Vagrant is good for developers that isolates machine dependencies and their configurations within a single disposable, consistent environment irespective of your OS such as Linux, Mac OS X, or Windows, everyone will  have the same environment, against the same dependencies and configured the same way.

**Open terminal and follow along**
### Install homebrew
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Once installed:
```
brew doctor
brew update
```
### Install VirtualBox Cask
* Use the following commands to install it
``` 
brew cask install virtualbox
```
### Install Vagrant Cask
* Run the following commands to install vagrant
``` 
brew cask install vagrant
```
### Setting up Vagrant Environment
* Its time to setup Vagrant project environment, run the commands below to create a project folder in your home directory
* for projectName use the vm you are going to use with. Try Alpine if you need light VM.
``` bash
mkdir ~/vms
mkdir ~/vms/<project-name>
touch ~/vms/<project-name>/Vagrantfile

```
* Initialize the vagrant envionment
* The following command will create a unbuntu VM
* Suppose if you want to install a different distro such as Centos use <b>centos/7</b>
``` bash
vagrant init ubuntu/bionic64
```
for alpine 
```
vagrant init alpine/alpine64
```
```
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
```
* Starting the VM
``` bash
vagrant up
```
* If you get the following message you are sucessfull in creating your first VM using vagrant
``` bash
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Checking if box 'ubuntu/bionic64' is up to date...
==> default: Machine already provisioned. Run `vagrant provision` or use the `--provision`
==> default: flag to force provisioning. Provisioners marked to run always will still run.
```
* Login into the vm 
``` bash
vagrant ssh
```
* check the version of the OS
``` bash
cat /etc/os-release 
NAME="Ubuntu"
VERSION="18.04.5 LTS (Bionic Beaver)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 18.04.5 LTS"
VERSION_ID="18.04"
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
VERSION_CODENAME=bionic
UBUNTU_CODENAME=bionic
```
* Logout or exit from the vm 
```
exit
logout
Connection to 127.0.0.1 closed.
```
* stop the running VM
``` bash
vagrant halt
==> default: Attempting graceful shutdown of VM...
```
* check the status of a VM
``` bash
vagrant status 
Current machine states:

default                   poweroff (virtualbox)

The VM is powered off. To restart the VM, simply run `vagrant up`
```
* Restart the VM
``` bash
vagrant up
```
* Complete deletion of VM use the destroy command
```
vagrant destroy
    default: Are you sure you want to destroy the 'default' VM? [y/N] y
==> default: Forcing shutdown of VM...
==> default: Destroying VM and associated drives...
```

[Back to the mainpage](https://github.com/blrk/learn-devops.io/wiki)