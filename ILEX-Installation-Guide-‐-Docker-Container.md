NOTE - THIS IS OUTDATED AND WILL NOT WORK WITH THE CURRENT BUILD OF ILEX!

Download [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Once installed, you will have access to a number of docker commands, see `docker --help`.

Clone the ILEX repo:
`git clone https://github.com/tdial2000/ILEX.git -b <branch>`

In the repository is the directory `docker/` with the necessary files needed to build the ILEX docker container.

`cd` into the ILEX repository and run the following command to first build a docker image:

`docker build -t <image_name> --no-cache -f docker/Dockerfile .`

Now you can build the container:

`docker run -td --name <container_name> <image_name>`

Make sure to include the `-t` and `-d` options, see `docker run --help`.

`--volume` is a useful option here to mount a directory to the container.

Now you can enter the container shell with the following command:

`docker exec -it <container_name>`.

# Useful commands
To leave the container shell, run `exit`. This will leave the interactive shell but keep the container active, making it easy to go back into the container.

To stop the container, run `docker stop <container_name>`.

To remove the container, run `docker rm <container_name>`.

To remove the image, run `docker rmi <image_name>`. (you may need to add the -f option to force remove the image)

# Plotting and displaying images in Docker container

By default A Docker container will not have access to your host X server, meaning you will not be able to make interactive plots using `matplotlib` or open image files within the container using `display <image name>`. To solve this issue we need to do a few things.

**NOTE**: These instructions are specifically for MacOS. MacOS and Windows need Docker Desktop to run Docker Engine (needed for running and making docker containers/images). Docker Desktop uses a Virtual Environment to achieve this, which makes it difficult to display images/plots inside a docker container using the DISPLAY ports (see this forum [post](https://forums.docker.com/t/cannot-open-gui-in-docker-container/138551)). From what I could find online, this is easier to achieve on Linux distro's (see this forum [post](https://stackoverflow.com/questions/16296753/can-you-run-gui-applications-in-a-linux-docker-container/25280523#25280523) which also has potential solutions for windows).

1. Get your MAC `IP` address:

`IP=$(/usr/sbin/ipconfig getifaddr en0)`

2. Add `IP` address to access control list

`/opt/X11/bin/xhost + "$IP"`

3. Run the container with the added options `-e DISPLAY="${IP}:0"` and `-v /tmp/.X11-unix:/tmp/.X11-unix`

`docker run -td -e DISPLAY="${IP}:0" -v /tmp/.X11-unix:/tmp/.X11-unix <container_name>`

This should give the docker container access to the X11 files, allowing you to use the MAC DISPLAY ports.

# Notes
A useful feature of docker is that any mounted filesystem is open, meaning that any file edited/added in the original filesystem will show up in the container, even when inside the container through an interactive shell.