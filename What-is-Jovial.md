Jovial is a platform where a server of JupyterHub (an application that permits multiuser spawns of Jupyter notebooks) runs within a
Kubernetes infrastructure. The users have a personal account and the notebooks spawn in pods of a single docker container where the users' files are attached by docker volume.
The files are managed and mounted in the hosts by LustreFS.

So, in general, is a safe and high available implementation of a JupyterHub server with the collection of basic software needed to
do data analysis in an isolated and private persistent environment.

The next figure illustrates the general architecture