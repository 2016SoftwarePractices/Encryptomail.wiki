```
This guide was written for and used for
Virtualbox v5.0.14
Virtualbox v5.0.16

Download Oracle Virtualbox
https://www.virtualbox.org/wiki/Downloads
Setup should be the same for every system that can run virtualbox

Then, set up a virtual machine for Linux/Ubuntu.
Give it at least 2GB of memory and at least 8GB of disk space.
After it is set up, it may be a good idea to give the VM extra cores.
  Change Settings->System->Processor->Processor(s) to 2 or higher

Download Ubuntu 14.04 Desktop-x64 installer iso
http://www.ubuntu.com/download

Insert the iso into the VM's virtual CD/DVD drive, and boot the machine, and install Ubuntu with default settings.

After that, eject the install media from the virtual drive, and reboot the machine.
After it is up, and you have logged in, at the top menu, select Devices->Insert Guest Additions CD Image

If an autorun prompt pops up, click the bottom right button, 'Run'
If no autorun thing pops up, open up the 'files' application, navigate to the CD/DVD drive, and there should be a button in the top right of the window for 'Install Software'

Then, a number of guides show step by step how to set up ruby, rails, and mongodb on ubuntu
Set up Ruby/Node/Rails on ubuntu: https://gorails.com/setup/ubuntu/14.04
Set up mongoDB on ubuntu: https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

Notes:
-- When following the guide on gorails.com, while setting up git and running the command: ssh -T git@github.com
You may get a "Permission denied error", to fix this follow the instructions on https://help.github.com/articles/error-agent-admitted-failure-to-sign/
TLDR; you need to add your newly generated SSH key to your ssh agent by running ssh-add
-- When running the rails server, if it is intended to be connected to from outside, use `rails s -b 0.0.0.0` to bind it to the current machine's ip address, instead of just localhost.
```