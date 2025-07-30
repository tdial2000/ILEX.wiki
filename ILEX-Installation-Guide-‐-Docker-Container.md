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

1. 

# Notes
A useful feature of docker is that any mounted filesystem is open, meaning that any file edited/added in the original filesystem will show up in the container, even when inside the container through an interactive shell.