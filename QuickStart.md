### Quick Start

**ewsdocker/debian-base-gui** builds upon [ewsdocker/debian-base-gui](https://hub.docker.com/r/ewsdocker/debian-base-gui/) to include basic X11 client graphics packages to leverage the docker host's display.  

A docker image for [ewsdocker/debian-base-gui-gui](https://hub.docker.com/r/ewsdocker/debian-base-gui/) is available from [ewsdocker](https://hub.docker.com/r/ewsdocker).  

______  

**NOTE**

**ewsdocker/debian-base-gui** is designed to be used on a Linux system configured to support **Docker** _user namespaces_.  Refer to [ewsdocker Containers and Docker User Namespaces](https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview) for an overview and additional information.  

______  


**Installing ewsdocker/debian-base-gui**  

The following scripts will download the the selected **ewsdocker/debian-base-gui** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

**ewsdocker/debian-base-gui:9.5.0**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.0:/root \
               --name=debian-base-gui-9.5.0 \
           ewsdocker/debian-base-gui:9.5.0 lms-setup  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

 - the executable scripts have been copied to **~/bin**;  
 - the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;  
 - the associated **debian-base-gui-"version"** executable script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names;  

____  

**Executable scripts**  

**ewsdocker/debian-base-gui:9.5.0**  
  
    docker run -it \
               --rm \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v /tmp/.docker.xauth:/tmp/.docker.xauth \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-base-9.5.0:/workspace \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.0:/root \
               --name=debian-base-gui-9.5.0 \
           ewsdocker/debian-base-gui:9.5.0 /bin/bash

____  


**Simple tests**  

**Test 1**  

Copy the docker command above (*Creating a container*) and paste it into a docker host command line to create a temporary docker container named **debian-base-gui-9.5.0**.  At the *bash* prompt (**#**), enter the following command:  

    apt-get update
    apt-get install mousepad  
    /usr/bin/mousepad  

A graphical dialog should appear containing the *mousepad* editor main window.  Exit the *mousepad* program, then exit the container (*exit* 2 times).  

**Test 2**  

Add a new volume to the command above, mapping a local folder container text documents (e.g., *$HOME/Documents*) to an arbitrary folder in the container (e.g., */documents*):  

    -v ${HOME}/Documents:/documents  

Perform the steps in *Test 1* to open the mousepad application.  Using the mousepad file manager, browse to the new folder (*/documents*) and open a text document there.  

____  


**Packages**  

Among the additional packages are 
 
 - **dbus-x11**
 - **dmz-cursor-theme**
 - **file**
 - **fonts-dejavu**
 - **fonts-liberation**
 - **hicolor-icon-theme**
 - **libdbus-glib-1-2**
 - **libglib2.0**
 - **libx11-xcb-dev**
 - **libx11-xcb1**
 - **libxrender1**
 - **libxt6**
 - **xauth**
 - **xz-utils**

______   
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-base-gui/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-base-gui/wiki/EdgeTesting)  
