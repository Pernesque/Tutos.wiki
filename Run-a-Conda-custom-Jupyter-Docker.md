1. Get a Jupyter docker image on Docker Hub, the simplest is the best : [link](https://hub.docker.com/u/jupyter)  
2. Basically pull it : `docker pull jupyter/base-notebook:latest`  
The idea is to run a docker having the same conda virtual environment than your usual one. For this purpose:  
3. Create the .yaml of your virtual environment with Anaconda  
4. Fill your docker file as follow :  
![image](https://github.com/Pernesque/Tutos/assets/71657639/fe3aa5a7-5948-41a5-8d8b-d7ec58e825d8) 
Find the code below :  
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
You may find additional information [here](https://towardsdatascience.com/making-docker-and-conda-play-well-together-eda0ff995e3c) about this script.  

5. Now build your image :  `docker build --rm -t <image-tag> .`  
6. And run your container :  `docker run -p 8889:8888 <image-tag>:latest` the first port being your local's and the second (8888) your docker's. **Be careful, port 8888 must be available and not busy!**  
To check your running containers:  
![image](https://github.com/Pernesque/Tutos/assets/71657639/e0b1f170-289f-49e4-b43f-a500a16cd859)
7. Your terminal provides an adress followed by a token, open it in your browser, that's it!  
![image](https://github.com/Pernesque/Tutos/assets/71657639/d18c43a2-b127-4e1d-b705-d94a9fc90e63)

You may find additional information [here](https://github.com/augusto-herrmann/docker-jupyter-extensible)