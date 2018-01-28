## Welcome to the EarthWalk Software Wiki pages.

#### Visit the [EarthWalk Software Web Site](https://earthwalksoftware.github.io/).  
____
**The links given below are presented in the following format**:  

    <GitHub Project URL> - <DockerHub Project URL>  
____  
#### Docker-CE Projects  
- [Alpine _htop_](https://github.com/EarthWalkSoftware/docker-alpine-htop) - [earthwalksoftware/alpine-htop](https://hub.docker.com/r/earthwalksoftware/alpine-htop/)  
  + Linux htop for docker host in an Alpine Linux container.  An example of the use of Linux **PID Namespace** (*--pid=host*) virtualization.  
- [Alpine LAMPS](https://github.com/EarthWalkSoftware/docker-alpine-LAMPS) - [earthwalksoftware/alpine-lamps](https://hub.docker.com/r/earthwalksoftware/alpine-lamps/)  
  + A quick and reliable way to install LAMPS systems using Docker containers.  
- [Alpine NGINX Experimental](https://github.com/EarthWalkSoftware/alpine-nginx/wiki/EarthWalkSoftware-NGINX-Experimental) - [earthwalksoftware/alpine-nginx](https://github.com/EarthWalkSoftware/alpine-nginx/wiki/EarthWalkSoftware-NGINX-Experimental)  
  + Based on the latest NGINX mainline version in an Alpine Linux edge docker image.  
- [Alpine Registry SSL](https://github.com/EarthWalkSoftware/alpine-registry-ssl) - [earthwalksoftware/docker-registry-ssl](https://hub.docker.com/r/earthwalksoftware/docker-registry-ssl/)  
  + Implements an interactive console-based ssl certificate generator for use with *docker registry* using *openssl*.  
- [Alpine SVN](https://github.com/EarthWalkSoftware/alpine-svn/) - [earthwalksoftware/alpine-svn](https://hub.docker.com/r/earthwalksoftware/alpine-svn/)  
  + AlpineLinux + Subversion + Apache 2 + WebDav.  
____  
- [Debian Base](https://github.com/EarthWalkSoftware/debian-base/) - [earthwalksoftware/debian-base](https://hub.docker.com/r/earthwalksoftware/debian-base/)  
  + A **Debian 9** docker image with supervisor and init.
- [Debian Base Gui](https://github.com/EarthWalkSoftware/debian-base-gui/) - [earthwalksoftware/debian-base-gui](https://hub.docker.com/r/earthwalksoftware/debian-base-gui/)    
  + Builds upon **earthwalksoftware/debian-base** to create a basic X11 framework to run gui dialogs on the docker host display.  
____  
- [Kaptain Debian](https://github.com/EarthWalkSoftware/kaptain-debian/) - [earthwalksoftware/kaptain-debian](https://hub.docker.com/r/earthwalksoftware/kaptain-debian/)  
  + Creates a docker container from the [earthwalksoftware/debian-base-gui](https://hub.docker.com/r/earthwalksoftware/debian-base-gui/) image and [Kaptain](http://kaptain.sourceforge.net/), a graphical front-end tool for creating dialog interfaces for command-line programs.
____   
#### Notes  
- **Install Docker-CE**  
  + [Debian 9](https://github.com/EarthWalkSoftware/earthwalksoftware.github.io/wiki/Install-Docker-CE-on-Debian-9)  

____   
#### Exercises  
- [pkgcache](https://github.com/EarthWalkSoftware/earthwalksoftware.github.io/wiki/pkgcache----a-simple-%22plug-in%22-for-Docker-build)  
    + A simple **alpine-nginx** package server to provide an easy method for injecting non-repository packages into a Docker build process in a consistent and repeatable manner.  
____  

