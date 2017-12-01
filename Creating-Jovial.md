Once you have deployed your Kubernete Cluster you have to add a jovial namespace and the services. This can be accomplished by using [this yaml](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovial-rbac-settings.yaml).

Next, you have to create service, serviceaccount and secret

```
kubectl -n jovial describe serviceaccount jovial
kubectl -n jovial describe secret jovial-token-<xxxx> #En el output se encuentra el <token>
```

Next, you have to replace *secretName* and deploy using this [yaml of jovial](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/deploy-hub.yaml)

* Note: Make sure that the network specified in the yaml is the same as your jovial namespace.

As you can see in the yaml we use a docker registry to have ours docker images, including the jupyterhub image. If you read [the "Installing Kubernetes Services" guide](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/wiki/) then you may have the docker registry. 

The dockerfile used to deploy jovial is [this](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/Dockerfile). to add it to the registry and build it you have to execute:

```
docker build --rm -t 10.100.0.3:5000/jovial/hub . 

docker push 10.100.0.3:5000/jovial/hub
```
* Note: We put this commands into an [script](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/build.sh)
* Note: The [configuration file](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/jupyterhub_config.py) has to be in the same folder. In general, we maintain all the files in the [hub/](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/tree/master/hub) folder, we recomend this to have order and control over your files.

### The configuration file

[The configuration file](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/jupyterhub_config.py) is the most important file and we'll explain it here:

```
c.JupyterHub.authenticator_class = 'ldapauthenticator.LDAPAuthenticator' 
c.LDAPAuthenticator.server_address = '10.6.91.26' 
c.LDAPAuthenticator.bind_dn_template = 'uid={username},dc=cm,dc=cluster'
c.LDAPAuthenticator.use_ssl = False
c.JupyterHub.confirm_no_ssl = True
c.LDAPAuthenticator.server_port = 389
c.PAMAuthenticator.open_sessions = False

```

We use ldap authenticator, you can note it in the [dockerfile](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/Dockerfile) where we install it, then we set the server address, port, and the dn branch. If you use another authenticator you should read [this](https://github.com/jupyterhub/jupyterhub/wiki/Authenticators).

```
c.JupyterHub.spawner_class = 'kubespawner.KubeSpawner'
c.JupyterHub.ip = '0.0.0.0'
c.JupyterHub.hub_ip = '0.0.0.0'
c.KubeSpawner.start_timeout = 60 * 5

c.KubeSpawner.singleuser_image_spec = '10.100.0.3:5000/jovial/jovialuser:latest'
c.KubeSpawner.singleuser_image_pull_policy = 'Always'
c.KubeSpawner.hub_connect_ip = '10.100.0.2'

```
Here we specified that we use KubeSpawner, the single-user image spec is the one that [we use](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovialuser/Dockerfile). Note that the image has to be built and pulled in the registry.

* Note: We pull always the images in Kubernetes.
* Note: We set an static ip address of the Hub. make sure that the hub always will have this ip address or in an event where Kubernete re-build the Hub, the address may change and the KubeSpawner may not found the Hub.

```
c.KubeSpawner.environment = { 
        'HOME': lambda spawner: '/home/'+str(spawner.user.name),
        'USER': lambda spawner: spawner.user.name ,
        'NOTEBOOK_DIR': lambda spawner: '/home/'+ str(spawner.user.name)
}

c.KubeSpawner.volume_mounts = [{
    'name': '{username}',
    'mountPath': '/home/{username}'
}]

c.KubeSpawner.volumes = [{
    'name': '{username}',
    'hostPath': {
       'path': '/mnt/lustrefs/users/home/{username}'
    }
        
}]
c.Spawner.http_timeout = 30000
c.KubeSpawner.namespace = "jovial"
```
By setting the environment variable we pass the users' information to the container, then, our single-user script can recreate the exact same user that owns the files mounted in the container. the ``c.KubeSpawner.volume_mounts`` variable indicates where the volume will be mounted and ``c.KubeSpawner.volumes`` from where will be mounted. 

* Note: This is why all the users' file systems have to be mounted in the same path in all the nodes (as we say in the [file system part](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/wiki/Hardware-Infrastructure) of the hardware guide, and the path has to be the one indicated in ``c.KubeSpawner.volumes``  ).
* Note: the namespace is the same that we created with [this yaml](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/jovial-rbac-settings.yaml).

``` 
c.JupyterHub.extra_log_file = '/var/log/jupyterhub'
c.JupyterHub.cleanup_servers = False
c.Spawner.args= ['--NotebookApp.iopub_data_rate_limit = 1000000000']
```
These variables are mics configurations, you can ignore them.

