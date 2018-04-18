## ewsdocker/debian-base-gui  
**ewsdocker/debian-base-gui** builds upon **ewsdocker/debian-base** to include basic X11 client graphics packages to leverage the docker host's display.  

A docker image for [ewsdocker/debian-base-gui](https://hub.docker.com/r/ewsdocker/debian-base-gui/) is available from [ewsdocker](https://hub.docker.com/r/ewsdocker) at [Doc Hub](https://hub.docker.com).  

______  
### Docker Tags  

**docker pull** will pull the **latest** image by default, but you can specify other versions (or tags) in the Docker **Tags** link, above.  For a description of how the debian-base-gui tags work, go to the [Docker Tags](https://github.com/ewsdocker/debian-base-gui/wiki/Docker-Tags) page of the [ewsdocker debian-base-gui Wiki](https://github.com/ewsdocker/debian-base-gui/wiki).  

----  

**Read more** about **ewsdocker/debian-base-gui** at [Eewsdocker debian-base-gui Wiki](https://github.com/ewsdocker/debian-base-gui/wiki).  

______  

### Packages  

Among the additional packages are  
<ul>
  <li><b>dbus-x11</b></li>
  <li><b>dmz-cursor-theme</b></li>
  <li><b>file</b></li>
  <li><b>fonts-dejavu</b></li>
  <li><b>fonts-liberation</b></li>
  <li><b>hicolor-icon-theme</b></li>
  <li><b>libdbus-glib-1-2</b></li>
  <li><b>libglib2.0</b></li>
  <li><b>libstdc++6</b></li>
  <li><b>libx11-xcb-dev</b></li>
  <li><b>libx11-xcb1</b></li>
  <li><b>libxrender1</b></li>
  <li><b>libxt6</b></li>
  <li><b>xauth</b></li>
  <li><b>xz-utils</b></li>
</ul>  

______  
### Creating a container  

The following command will create a docker container named *gui* and start a console version of *bash*:  

    docker run -it \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v /tmp/.docker.xauth:/tmp/.docker.xauth \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               --rm \
               --name=gui \
           ewsdocker/debian-base-gui /bin/bash   

______  
### Docker RUN options  

The following settings are (the minimum) required docker RUN options for all containers created using, or deriving **FROM**, the **ewsdocker/debian-base-gui** docker image:  

#### Environment variables  

- *DISPLAY*  
Used to set the docker host's display to use. Normally, set to the default host display  

    -e DISPLAY=unix${DISPLAY}

#### Volumes

- *X11-unix*  
Maps the *docker container*'s to the *docker host*'s X11 driver. Normally set to  

    -v /tmp/.X11-unix:/tmp/.X11-unix  

- *docker.xauth*  
Maps the docker container's to the docker host's xauth file.  Normally set to  

    -v /tmp/.docker.xauth:/tmp/.docker.xauth  

- *.Xauthority*  
Maps the  docker container's .Xauthority file to the docker host's .Xauthority file.  Normally set to  

    -v ${HOME}/.Xauthority:${HOME}/.Xauthority  
