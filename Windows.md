# Installing Docker Toolbox on Windows
To access docker on windows you need docker toolbox or docker desktop. Get the both here. 
<br>
[Docker Desktop](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)   
[Docker Toolbox](https://github.com/docker/toolbox/releases)<br>
**For Toolbox Installation**<br><p>
Download the latest version of Docker Toolbox **.exe** file.
Install Docker Toolbox by double-clicking the installer.<br>
The installer launches the “Setup - Docker Toolbox” dialog.<br>
If Windows security dialog prompts you to allow the program to make a change, choose Yes. The system displays the Setup - Docker Toolbox for Windows wizard.<br>
![Docker Installer](https://docs.docker.com/toolbox/images/installer_open.png)<br>
Press Next to accept all the defaults and then Install. <br>
Accept all the installer defaults. The installer takes a few minutes to install all the components:
When notified by Windows Security the installer will make changes, make sure you allow the installer to make the necessary changes. <br>
When it completes, the installer reports it was successful: <br>![Installation Successfull](https://docs.docker.com/toolbox/images/finish.png)<br>
Uncheck “View Shortcuts in File Explorer” and press Finish.<br>
The installer adds Docker Toolbox, VirtualBox, and Kitematic to your Applications folder. In this step, you start Docker Toolbox and run a simple Docker command.<br>
*On your Desktop, find the Docker QuickStart Terminal icon.*<br>
![Desktop](https://docs.docker.com/toolbox/images/icon-set.png)
<br>Click the Docker QuickStart icon to launch a pre-configured Docker Toolbox terminal.
<br>
If the system displays a User Account Control prompt to allow VirtualBox to make changes to your computer. Choose Yes.
<br>
The terminal does several things to set up Docker Toolbox for you. When it is done, the terminal displays the $ prompt.<br>
**Now Run docker commands in $ prompt**<br>
```
 $ docker run hello-world
 Unable to find image 'hello-world:latest' locally
 Pulling repository hello-world
 91c95931e552: Download complete
 a8219747be10: Download complete
 Status: Downloaded newer image for hello-world:latest
 Hello from Docker.
 This message shows that your installation appears to be working correctly.

 To generate this message, Docker took the following steps:
  1. The Docker Engine CLI client contacted the Docker Engine daemon.
  2. The Docker Engine daemon pulled the "hello-world" image from the Docker Hub.
     (Assuming it was not already locally available.)
  3. The Docker Engine daemon created a new container from that image which runs the
     executable that produces the output you are currently reading.
  4. The Docker Engine daemon streamed that output to the Docker Engine CLI client, which sent it
     to your terminal.

 To try something more ambitious, you can run an Ubuntu container with:
  $ docker run -it ubuntu bash
```
**For Docker Desktop kindly follow this page:[Docker Desktop Installation](https://docs.docker.com/docker-for-windows/install-windows-home/)**