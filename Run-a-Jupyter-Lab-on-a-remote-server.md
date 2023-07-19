1. To master the environment of your Jupyter script : install miniconda3 on remote server like [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html) 

2. Install Jupyter on your remote server [here](https://jupyter.org/install)  

3. To build the link between the localhost and the server most of the steps are written [here](https://docs.anaconda.com/anaconda/user-guide/tasks/remote-jupyter-notebook/)  
- First launch Jupyter Notebook from remote server, selecting a port number for <REMOTEPORT>: `jupyter notebook --no-browser --port=<REMOTEPORT>`  
- You can then access the notebook from your remote machine over SSH by setting up a SSH tunnel runnning the following command from your local machine: `ssh -L 8080:localhost:<REMOTEPORT> <REMOTE_USER>@<REMOTE_HOST>`  
- Get access to your Jupyter web page opening this adress http://localhost:8080/ in your favorite browser.  
**OR** the access to the notebook from your local machine can be facilitated by : 
- launching your Jupyter notebook like above
- reaching directly your remote machine adress specifying the port where Jupyter notebook is displayed : `http://<REMOTE_HOST>:<REMOTEPORT>` 

4. To select the correct environment for your Jupyter kernel : [here](https://stackoverflow.com/questions/53004311/how-to-add-conda-environment-to-jupyter-lab)  
In other words :  
```
(base)$ conda activate myenv           # . ./myenv/bin/activate in case of virtualenv
(myenv)$ conda install ipykernel
(myenv)$ ipython kernel install --user --name=<any_name_for_kernel>
(myenv)$ conda deactivate
```  
If you restart your jupyter notebook/lab you will be able to see the new kernel available. For newer versions of jupyter, kernel will appear without restarting the instance. Just refresh by pressing F5.

To install Jupyter on docker, tutorial is upcoming.