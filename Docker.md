Quickstart 
Dockerfile and docker build 
- File containing all commands to assemble image 
- Automated build 

Common docker file commonds 
- From - sets base image (can be repo name from docker hub) 
- Label adds metadata to image (eg my name)
- Worker sets working directly 
- Copy copies files and directories into an image 


Run executes shell commands in a new layer 
You should run these together to avoid creating more layers 
- (e.g. pip install Jupiter && pip install pandas) 

CMD determine what happens at runtime. Example:
- CMD [“python”, ‘hello-world.py”]


Example docker file 
# use latest python runtime as base image 
FROM python:3.6.3-alpine3.6
# set the working director to /app and copy current dir 
WORKDIR /app
COPY . /app
# install some libraries 
RUN -pip —no-cache-dir install numpy, pandas, seaborn, sklearn  
# Create a mountpoint (I think this is for data to persist) 
VOLUME /app
# run when container launches 
CMD [“python”, “hello_world.py”]


# lets say we want to mount the data folder (from local machine) path_to_folder/data_folder/
Docker run -v path_to_folder/data_folder:/app docker_image_name 

# build docker file, name the image “hello-world”, and the docker file is in the current directory 
docker build -t hello-world . 

# list current images 
docker images 

# we can now run 
docker run hello-world 

# get all the running containers 
docker -ps 

# get all containers 
docker -ps -a 

# we can start the image by using the container’s name 
# the ia is interactive, connecting to stdout 
# -d would be detached mode 
# —name would name the container 
docker start -ia <container name>


Making data persist: 
- Data disappears when we delete the continuer 
- Docker -cp is used to copy files in and out of containers 
- You can also mount volume insidede the container (preferred) 
    - Mount a local folder inside the container, will persist!  
docker run -v /full/local/path:/mounted_dir 

Connect to the outside world using port forwarding: 
# host port, container port 
Docker run -p 9999:8888 

You can use a .dockerignore

To kill a running container, use 
KILL 



Upload to docker hub 
Docker login
Docker push full_image_name 
# gettin the image 
Docker pull full_image_name

Then build and run  


Get the [community edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)



(wow this is way worse than I expected) 

Docker without too much jargon 
https://runnable.com/docker/python/dockerize-your-python-application
https://www.tutorialkart.com/docker/docker-image-with-python-application-example/