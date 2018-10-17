### Quick Start ewsdocker/debian-base-gui:9.5.5
**ewsdocker/debian-base-gui** is built on the **ewsdocker/debian-base** docker image, providing a simple GUI stack.  

Now with support branches for **GTK-3** and **GTK-2** versions.

<table border=1>  
 <thead>  
  <tr>  
   <th>Docker Tag</th>  
   <th>GitHub Branch</th>
   <th>Details</th>  
  </tr>  
 </thead>  
 <tbody>  
  <tr>  
   <th>&nbsp;9.5.5&nbsp;</th>  
   <th>&nbsp;master&nbsp;</th>
   <td>&nbsp;basic debian-base-gui without <i>gtk</i>/<i>qt</i> support&nbsp;</td>  
  </tr>  
  <tr>  
   <th>&nbsp;9.5.5-gtk3&nbsp;</th>  
   <th>&nbsp;gtk3&nbsp;</th>
   <td>&nbsp;with <i>gtk3</i> support&nbsp;</td>  
  </tr>  
  <tr>  
   <th>&nbsp;9.5.5-gtk2&nbsp;</th>  
   <th>&nbsp;gtk2&nbsp;</th>
   <td>&nbsp;with <i>gtk2</i> support&nbsp;</td>  
  </tr>  
 </tbody>  
</table>  
  

____  

**ewsdocker/debian-base-gui** builds upon [ewsdocker/debian-base-gui](https://hub.docker.com/r/ewsdocker/debian-base-gui/) to include basic X11 client graphics packages to leverage the docker host's display.  

A docker image for [ewsdocker/debian-base-gui-gui](https://hub.docker.com/r/ewsdocker/debian-base-gui/) is available from [ewsdocker](https://hub.docker.com/r/ewsdocker).  

______  

#### What's new or changed in this version?  
Version notes are available on the [ewsdocker wiki](https://github.com/ewsdocker/ewsdocker.github.io/wiki) at [notes-debian-base-gui](https://github.com/ewsdocker/ewsdocker.github.io/wiki/notes-debian-base-gui).  

____  

**NOTE**

**ewsdocker/debian-base-gui** is designed to be used on a Linux system configured to support **Docker** _user namespaces_.  Refer to [ewsdocker Containers and Docker User Namespaces](https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview) for an overview and additional information.  

______  


### Installing ewsdocker/debian-base-gui  

The following scripts will download the selected **ewsdocker/debian-base-gui** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

**ewsdocker/debian-base-gui:9.5.5**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5:/root \
               --name=debian-base-gui-9.5.5 \
           ewsdocker/debian-base-gui:9.5.5 lms-setup  

____  

**ewsdocker/debian-base-gui:9.5.5-gtk3**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5-gtk3:/root \
               --name=debian-base-gui-9.5.5-gtk3 \
           ewsdocker/debian-base-gui:9.5.5-gtk3 lms-setup  

____  

**ewsdocker/debian-base-gui:9.5.5-gtk2**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5-gtk2:/root \
               --name=debian-base-gui-9.5.5-gtk2 \
           ewsdocker/debian-base-gui:9.5.5-gtk2 lms-setup  

____  
Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;/userbin&nbsp;</th>
   <td>~/bin</td>
  </tr>
  <tr>
   <th>&nbsp;/usrlocal&nbsp;</th>
   <td>~/.local</td>
  </tr>
  <tr>
   <th>&nbsp;/conf&nbsp;</th>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <th>&nbsp;/root&nbsp;</th>
   <td>~/.config/docker/debian-base-9.5.5</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;LMS_BASE&nbsp;</th>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>
  <tr>
   <th>&nbsp;LMSBUILD_VERSION&nbsp;</th>
   <td>OPTIONAL<br>
   set to the <b>tag</b> (i.e. - version) for custom tag names</td>
  </tr>
 </tbody>
</table>
</ul>  

____  

### Running the installed scripts  

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

 - the executable scripts have been copied to **~/bin**;  
 - the associated **debian-base-gui-"version"** executable script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names;  

____  

#### Execution scripts  
**ewsdocker/debian-base-gui:9.5.5**  
  
    docker run -it \
               --rm \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v /tmp/.docker.xauth:/tmp/.docker.xauth \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-base-9.5.5:/workspace \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5:/root \
               --name=debian-base-gui-9.5.5 \
           ewsdocker/debian-base-gui:9.5.5 /bin/bash

____  

**ewsdocker/debian-base-gui:9.5.5-gtk3**  
  
    docker run -it \
               --rm \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v /tmp/.docker.xauth:/tmp/.docker.xauth \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-base-9.5.5-gtk3:/workspace \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5-gtk3:/root \
               --name=debian-base-gui-9.5.5-gtk3 \
           ewsdocker/debian-base-gui:9.5.5-gtk3 /bin/bash

____  

**ewsdocker/debian-base-gui:9.5.5-gtk2**  
  
    docker run -it \
               --rm \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v /tmp/.docker.xauth:/tmp/.docker.xauth \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-base-9.5.5-gtk2:/workspace \
               -v ${HOME}/.config/docker/debian-base-gui-9.5.5-gtk2:/root \
               --name=debian-base-gui-9.5.5-gtk2 \
           ewsdocker/debian-base-gui:9.5.5-gtk2 /bin/bash

____  
#### Simple tests  
**Test 1**  

Copy the docker command above (*Creating a container*) and paste it into a docker host command line to create a temporary docker container named **debian-base-gui-9.5.5**.  At the *bash* prompt (**#**), enter the following command:  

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

**All branches**  
 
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

**Additional packages included in the gtk3 branch**  

 - **libgtk-3-0**  
 - **libgtk-3-bin**  
 - **libgtk-3-common**  

**Additional packages included in the gtk2 branch**  

 - **libgtk2.0-0**  
 - **libgtk2.0-bin**  
 - **libgtk2.0-common**  

______   
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-base-gui/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Bleeding-edge Testing](https://github.com/ewsdocker/debian-base-gui/wiki/EdgeTesting)  
