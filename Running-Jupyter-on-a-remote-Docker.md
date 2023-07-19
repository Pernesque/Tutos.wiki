This tutorial concatenates two previous tutorials : [How to run a conda custom Jupyter Docker](https://gitlab.heverett.com/peatwhee/developpement/-/wikis/Run-a-Conda-custom-Jupyter-Docker) and [How to run a Jupyter Lab on a remote server](https://gitlab.heverett.com/peatwhee/developpement/-/wikis/Run-a-Jupyter-Lab-on-a-remote-server).

The first step consists in building your docker image on your remote machine or server following [these instructions](https://gitlab.heverett.com/peatwhee/developpement/-/wikis/Run-a-Conda-custom-Jupyter-Docker)  :
1. Get a Jupyter docker image on [Docker Hub](https://hub.docker.com/u/jupyter) , the simplest is the best :   
2. Basically pull it : `docker pull jupyter/base-notebook:latest`  
The idea is to run a docker having the same conda virtual environment than your usual one. To do so:  
3. Create the .yaml of your virtual environment with Anaconda  
4. Fill your docker file as follow :  
```
FROM jupyter/base-notebook
COPY HagilyUbuntu.yaml hagilyubuntu.yaml
RUN conda env create -f hagilyubuntu.yaml
SHELL ["conda","run","-n","HagilyUbuntu","/bin/bash","-c"]
RUN conda install ipykernel &&\
   ipython kernel install --user --name=kernelhagilyubuntu
SHELL ["/bin/bash","-c"]
RUN conda init
RUN echo 'conda activate HagilyUbuntu' >> ~/.bashrc`
```
5. To send your .yaml and your Docker file on the remote server  from your local host :
`scp My/source/HagilyUbuntu.yaml <login>@<destination>:/home/Projets`
6. Now build your image on your remote server and choose a name for your image tag, `.` being the current folder:  `docker build --rm -t <image-tag> .`  
7. And run your container on your remote server :  
`docker run -p <REMOTEMACHINEPORT>:<DOCKERPORT> <image-tag>:latest`  
ex : `docker run -p 8889:8888 docker-custom-kernel:latest`
- the first port being your remote machine's <REMOTEMACHINEPORT> can be anything like `8889`
- the second your docker's <DOCKERPORT> is usually `8888` if not already busy.  
8. Finally reach directly your container with your remote machine address specifying the port where Jupyter notebook is displayed :  
`http://<REMOTE_HOST>:<REMOTEMACHINEPORT>`  
9. Congrats! you may have succeeded finding this page. Save your password access by getting the token provided in your remote machine's shell.
![image](uploads/e02dc93f4fbce8cf85d46abb0f862eda/image.png)
10. Here you are, the docker offers you to work with your usual conda environment.
![image](uploads/20fa66b84f54f890deb5adf505a5ac19/image.png)
11. Warning! Your docker erases your data once shut down. Save your data in [volumes](https://docs.docker.com/engine/reference/builder/#volume)
- To create a volume that can be shared (Host Volume instead of Anonymous or Named Volume) add the following argument to your `docker run` command line :  
```
docker run -d -p <REMOTEMACHINEPORT>:<DOCKERPORT> <image-tag>:latest \
-v /path/to/my/<foldername>:/path/to/jupyter
```
- To stop your container, find it's id running :  
`docker ps -a` and  
`docker stop <mydockerid>`

author : Victor P.
credits : Geoffrey V. and Thomas M.