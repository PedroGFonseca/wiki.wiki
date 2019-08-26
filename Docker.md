# Quickstart 

## Basics
#### Dockerfile and docker build 
- File containing all commands to assemble image 
- Automated build 

#### Common docker file commands 
- `FROM` - sets base image (can be repo name from docker hub) 
- `LABEL` adds metadata to image (eg maintainer="my name", seems optional)
- `WORKDIR` sets working directly (think of this as a mkdir) 
- `COPY` copies files and directories into an image 

#### Run executes shell commands in a new layer 
You should run these together to avoid creating more layers 
Example: `pip install Jupiter && pip install pandas` 

#### CMD determine what happens at runtime. Example:
`CMD python3 my_script.py”`


## Example docker file 
```
# use latest python runtime as base image 
FROM python:3.6.3-alpine3.6
#  set the working director to /app and copy current dir 
WORKDIR /app
COPY . /app
#  install some libraries 
RUN -pip —no-cache-dir install numpy, pandas, seaborn, sklearn
#  Create a mountpoint (I think this is for data to persist) 
VOLUME /app
#  run when container launches 
CMD python3 my_script.py
```

#### lets say we want to mount the data folder (from local machine) path_to_folder/data_folder/
`docker run -v path_to_folder/data_folder:/app docker_image_name`

#### build docker file, name the image “my-app”, and the docker file is in the current directory 
`docker build -t my-app . `

#### list current images 
`docker images` 

#### we can now run 
`docker run my-app` 

#### get all the running containers 
`docker ps` 

#### get all containers 
`docker ps -a `

#### we can start the image by using the container’s name 
the ia is interactive, connecting to stdout 
-d would be detached mode 
—name would name the container 
`docker start -ia <container name>`

## Making data persist: 
- Data disappears when we delete the continuer 
- `docker -cp` is used to copy files in and out of containers 
- You can also mount volume insidede the container (preferred) 
- Mount a local folder inside the container, will persist!  
`docker run -v /full/local/path:/mounted_dir` 

Connect to the outside world using port forwarding: 
Note: host port, container port 
`Docker run -p 9999:8888` 

#### You can use a .dockerignore

#### To kill a running container, use 
`KILL` 
#### To kill all running containers: 
`docker rm $(docker ps -aq)`


## Upload to docker hub 
`docker login`
`docker push full_image_name` 
# getting the image 
`docker pull full_image_name`

Then build and run :) 

# Debugging 
It would seem that for Python 3.7 this may be needed: 
```
RUN apk update
RUN apk add make automake gcc g++ subversion python3-dev
```

#### Installing on Google Compute Engine 
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic test"
sudo apt update
sudo apt install docker-ce
```

#### failed to dial gRPC: cannot connect to the Docker daemon. Is 'docker daemon' running on this host?
Answer: just run it in sudo 

#### Python failed with code 1
May just be lack of memory, try a bigger machine 

# Installing on the mac 
Get the [community edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)
(wow this is way worse than I expected) 

Docker without too much jargon 
https://runnable.com/docker/python/dockerize-your-python-application
https://www.tutorialkart.com/docker/docker-image-with-python-application-example/