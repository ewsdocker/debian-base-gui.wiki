### Building a debian-base-gui container  

   * **Table of Contents**
      * [Building the Container](https://github.com/ewsdocker/debian-base-gui/wiki/Building#building-the-container)  
         * [Build arguments](https://github.com/ewsdocker/debian-base-gui/wiki/Building#build-arguments)  

____  
#### Building the Container  

The new image should be built from the current source folder:  

<ol>
 <li>
  Switch to the debian-base-gui source folder.  <br><br>
  For example:  

    cd ~/Development/ewskaptain/debian-base-gui

 </li>
 <li>
  Copy and paste the following command to build the current source:  

    docker build -t debian-base-gui:mine .  
 </li>
</ol>  

____  
<ul>  

#### Build arguments  
Build arguments are the docker build equivalent of docker run environment variables.  They allow the setting of build parameters from the command-line, allowing for on-the-fly configurations at the start of the build, without having to make a permanent change to the source. This is especially useful when building from source not located on the local (build) host.  


Build arguments are specified in the docker build command using the --build-arg option. 


<ul>
<dl>

 <dt>ARG_VERSION</dt>
  <dd>version of the debian-base-gui (9.6.3)</dd>

 <dt>ARG_VERS_EXT</dt>
  <dd>version extension of debian-base-gui to build  
   <br /><br />
   <ul>
   <table>
    <tr>
      <th>&nbsp;ARG_VERS_EXT&nbsp;</th>
      <th>&nbsp;Version&nbsp;</th>
      <th>&nbsp;Docker Tag&nbsp;</th>
      <th>&nbsp;debian-base&nbsp;</th>
    </tr>
    <tr>
      <th>&nbsp;</th>
      <td>&nbsp;master</td>
      <td>9.6.3</td>
      <td>9.6.1</td>
    </tr>  
    <tr>
      <th>"-gtk2"</th>
      <td>&nbsp;GTK-2</td>
      <td>9.6.3-gtk2</td>
      <td>9.6.1-gtk2</td>
    </tr>
    <tr>  
      <th>"-gtk3"</th>
      <td>&nbsp;GTK-3</td>
      <td>9.6.3-gtk3</td>
      <td>9.6.1-gtk3</td>
    </tr>
   </table>
   </ul>
  </dd>

 <dt>ARG_GUI_VERS</dt>
  <dd>version of debian-base-gui (9.6.1)</dd>

</dl>
</ul> 

____  
For example, build the debian-base-gui gtk3 version of the current release
on the docker host:
<ul>  

  cd to the directory containing debian-base-gui Dockerfile

    docker build -t ewsdocker/debian-base-gui:9.6.3-gtk3 \
                 --build-arg ARG_VERSION="-gtk3" \
                 --build-arg ARG_SOURCE=http://alpine-nginx-pkgcache \
                 --network=pkgnet .

</ul>  

____  
To build the debian-base-gui standard (master) version of the current release from the
kaptain source repository:  
<ul>  
   cd to the directory containing debian-base-gui Dockerfile

     docker build -t ewsdocker/debian-base-gui:9.6.3 .

</ul>  
</ul>   

____  
Additional information about the --build-arg option usage, refer to the docker build command documentation [Build Time Variables](https://docs.docker.com/engine/reference/commandline/build/#set-build-time-variables---build-arg), or maybe [Understanding Docker Build Args, Environment Variables and Docker Compose Variables](https://vsupalov.com/docker-env-vars/).  
