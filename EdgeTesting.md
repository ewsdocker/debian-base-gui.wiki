### Bleeding-edge Testing  

      * [Bleeding-edge testing](https://github.com/ewsdocker/debian-base-gui/wiki/EdgeTesting#overview)  
         * [Installing debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki/EdgeTesting#Installing-debian-base-gui)  

____  
### Overview  
The _bleeding-edge_ development tag edge is the next Docker tag release.  This means that, during its lifetime, the edge source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named 9.6.4 does not mean that it is no longer bleeding-edge. Don't expect it to work.

#### Installing debian-base-gui  
**debian-base-gui:edge**  
<ul>

edge is the Docker tag for the GitHub development version, and future Docker release tag, 9.6.4.

    docker pull ewsdocker/debian-base-gui:edge
    docker tag ewsdocker/debian-base-gui:edge ewsdocker/debian-base-gui:9.6.4
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.4:/root \
               --name=debian-base-gui-9.6.4 \
           ewsdocker/debian-base-gui:9.6.4 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/debian-base-gui:edge  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.4  

</ul>  

____  
**ewsdocker/debian-base-gui:edge-gtk3**  
<ul>

edge-gtk3 is the Docker tag for the GitHub development version, and future Docker release tag, 9.6.4-gtk3.

    docker pull ewsdocker/debian-base-gui:edge-gtk3
    docker tag ewsdocker/debian-base-gui:edge-gtk2 ewsdocker/debian-base-gui:9.6.4-gtk3
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.4-gtk3:/root \
               --name=debian-base-gui-9.6.4-gtk3 \
           ewsdocker/debian-base-gui:9.6.4-gtk3 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/debian-base-gui:edge-gtk3  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.4-gtk3  

</ul>  

____  

**ewsdocker/debian-base-gui:edge-gtk2**  
<ul>

edge-gtk2 is the Docker tag for the GitHub development version, and future Docker release tag, 9.6.4-gtk2.

    docker pull ewsdocker/debian-base-gui:edge-gtk2
    docker tag ewsdocker/debian-base-gui:edge-gtk2 ewsdocker/debian-base-gui:9.6.4-gtk2
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-base-gui-9.6.4-gtk2:/root \
               --name=debian-base-gui-9.6.4-gtk2 \
           ewsdocker/debian-base-gui:9.6.4-gtk2 lms-setup  

optional step (clean up the docker images):

    docker rmi ewsdocker/debian-base-gui:edge-gtk2  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/debian-base-gui:9.6.4-gtk2  

</ul>  

