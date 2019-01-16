### Bleeding-edge Testing  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release.  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.6.2** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/debian-base-gui:edge**  
<ul>

**photon-edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.6.2**.

    docker pull ewsdocker/debian-base-gui:edge
    docker tag ewsdocker/debian-base-gui:edge ewsdocker/debian-base-gui:9.6.2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.2:/root \
               --name=debian-base-gui-9.6.2 \
           ewsdocker/debian-base-gui:9.6.2 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-base-gui:edge  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.2  

</ul>  

____  
**ewsdocker/debian-base-gui:edge-gtk3**  
<ul>

**edge-gtk3** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.6.2-gtk3**.

    docker pull ewsdocker/debian-base-gui:edge-gtk3
    docker tag ewsdocker/debian-base-gui:edge-gtk2 ewsdocker/debian-base-gui:9.6.2-gtk3
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.2-gtk3:/root \
               --name=debian-base-gui-9.6.2-gtk3 \
           ewsdocker/debian-base-gui:9.6.2-gtk3 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-base-gui:edge-gtk3  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.2-gtk3  

</ul>  

____  

**ewsdocker/debian-base-gui:edge-gtk2**  
<ul>

**edge-gtk2** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.6.2-gtk2**.

    docker pull ewsdocker/debian-base-gui:edge-gtk2
    docker tag ewsdocker/debian-base-gui:edge-gtk2 ewsdocker/debian-base-gui:9.6.2-gtk2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.2-gtk2:/root \
               --name=debian-base-gui-9.6.2-gtk2 \
           ewsdocker/debian-base-gui:9.6.2-gtk2 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-base-gui:edge-gtk2  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.2-gtk2  

</ul>  

____  

[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-base-gui/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-base-gui/wiki/Docker-Tags)  
