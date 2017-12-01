As we saw in the previous part, we indicated to the Hub to use a docker image where to spawn the notebooks. As we can see in [the image](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovialuser/Dockerfile), we copy a script to install conda and another to prepare the user environment, the [jovialuser.sh](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovialuser/jovialuser.sh).

### jovialuser.sh 

The script have three goals: create the user inside the container that owns the files mounted, install all the basic libraries and modules of python and mics and launch the jupyter notebook that connects to the Hub.

```
#! /bin/bash
set -xe
if [ -z "$USER_ID" ]; then
	USER_ID=$(stat -c "%u" /home/$USER/)
fi
useradd -u $USER_ID -s $SHELL $USER
notebook_arg=""
if [ -n "${NOTEBOOK_DIR:+x}" ]
then
    notebook_arg="--notebook-dir=/home/$USER"
fi
"

```
Here we are using the environment variables passed by the jupyter configuration file to re-create the user inside the container.

```
export HOME=/home/$USER
export CONDA_DIR=/home/$USER/.conda/
export CONDA_ROOT=/home/$USER/.conda/
export PATH="${HOME}/.conda/bin:$PATH"

if [ ! -d "/home/$USER/.conda" ] && [ -n "$JPY_USER" ]
then
	su - $USER -c "/bin/bash /conda-installer.sh -f -b -p /home/$USER/.conda"
	su - $USER -c 'grep -q PATH=/home/$USER/.conda/bin:$PATH "/home/$USER/.bashrc" || echo "PATH=/home/$USER/.conda/bin:$PATH" >> /home/$USER/.bashrc '
	su - $USER -c "yes | /home/$USER/.conda/bin/pip install jupyterhub==0.8.0.b3 acalib"
	su -p - $USER -c "/home/$USER/.conda/bin/python -m ipykernel install --name=Jovial --user --display-name=Jovial"

fi
```
Here we are setting environment variables to set the user's conda as a root conda environment, then we install conda and add the bin/ folder of conda into the PATH.

Last, we install all the other basics package needed that are not part of the anaconda's default packages and create a kernel with the conda default environment.

Finally we run the jupyter-server script that connect the notebook to the Hub:

```
su -p - $USER -c "/home/$USER/.conda/bin/jupyterhub-singleuser --port=8888 --ip=0.0.0.0 --user=$JPY_USER --cookie-name=$JPY_COOKIE_NAME --base-url=$JPY_BASE_URL --hub-prefix=$JPY_HUB_PREFIX --hub-api-url=$JPY_HUB_API_URL --NotebookApp.iopub_data_rate_limit=1000000000 ${notebook_arg}"
```
### Build the image

Like the Hub image, we build the image and pull it to the registry. The jovialuser.sh must be in the same folder of the DockerFile. Once again we put all this in the same folder called  [jovialuser](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/tree/master/jovialuser) and make a [script](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovialuser/build.sh) that build and pull the image to the registry.
