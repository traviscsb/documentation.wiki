* 1. docker build -t friendlyname .  # Create image using this directory's Dockerfile
* 1. docker run -p 4000:80 friendlyname  # Run "friendlyname" mapping port 4000 to 80
* 1. docker run -d -p 4000:80 friendlyname         # Same thing, but in detached mode
* 1. docker container ls                                # List all running containers
* 1. docker container ls -a             # List all containers, even those not running
* 1. docker container stop <hash>           # Gracefully stop the specified container
* 1. docker container kill <hash>         # Force shutdown of the specified container
* 1. docker container rm <hash>        # Remove specified container from this machine
* 1. docker container rm $(docker container ls -a -q)         # Remove all containers
* 1. docker image ls -a                             # List all images on this machine
* 1. docker image rm <image id>            # Remove specified image from this machine
* 1. docker image rm $(docker image ls -a -q)   # Remove all images from this machine
* 1. docker login             # Log in this CLI session using your Docker credentials
* 1. docker tag <image> username/repository:tag  # Tag <image> for upload to registry
* 1. docker push username/repository:tag            # Upload tagged image to registry
* 1. docker run username/repository:tag                   # Run image from a registry
