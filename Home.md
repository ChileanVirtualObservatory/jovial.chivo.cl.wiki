# Welcome to Jovial 

# Comprehensive guide step by step how to deploy Jovial

## Hardware and system 
### Hardware

The host servers are 3 compute nodes with 2 CPUs Intel Xeon E5-2680 and 128 Gb of RAM each. 
The storage is Huawei Oceanstor(NAS)

### Software
All the nodes run CentOS 7 with kernel version 3.10.0-123.20.1.el7.x86_64 

## Introduction, architecture and goals

### What is Jovial?

Jovial is a platform where a server of JupyterHub (an application that permits multiuser spawns of Jupyter notebooks) runs within a
Kubernetes infrastructure. The users have a personal account and the notebooks spawn in pods of a single docker container where the users' files are attached by docker volume.
The files are managed and mounted in the hosts by LustreFS.

So, in general, is a safe and high available implementation of a JupyterHub server with the collection of basic software needed to
do data analysis in an isolated and private persistent environment.

The next figure illustrates the general architecture


## Firsts steps
### Kubeadm and Kubernetes basic

The first step is deploying Kubernetes. This is a complicated task if you want to do it with your bare hands,
but is easy with Kubeadm. [This guide](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/) will teach you how to install Kubeadm and how to make a Kubernete cluster.
* Note: In our implementation, we use Flanneld as our network plug-in and we created a namespace called jovial where the Jupyterhub server and the users' pods where allocated
#Kubernetes post-installation task


## Files and users
### File system
[The LustreFS Documentation](http://lustre.org/getting-started-with-lustre/) will show you how to install and use it.
Is not necessary use LustreFS for Jovial implementation but you'll need a file system over a network (i.e NFS). Once you have one you need to mount the users' files **in a specific path** in every Kubernetes node.
As an example we mount the files with
```
mount _OSS1_server_address_@o2ib:_OSS2_server_address_@o2ib:/lustrefs /mnt/lustrefs -t lustre

```
* Note: in this case, we have 2 OSS, the second is the failover of the first, and we mounted through Infiniband (o2ib) .

* Note:  we mounted in /mnt/lustrefs all lustre data, the users' home are in /mnt/lustrefs/users/home/. This information will be used by JupyterHub later.

### Users

Users are managed by LDAP, in [this guide](https://www.openldap.org/doc/admin24/OpenLDAP-Admin-Guide.pdf) you'll learn about how to install and manage users with it.

LDAP it's not necessary to deploy Jovial, but you will need a system of authentication supported by JupyterHub which attach users with them files by UID and can be used across all nodes (we encourage LDAP for this purpose) 



## JupyterHub

We deploy JupyterHub like an application in Kubernetes, to do this we made a [yhalm](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/blob/master/hub/deploy-hub.yaml) that describe all that is needed by JupyterHub to run as a service in Kubernetes.

* Note: the sub-network 10.100.0.0/16 is the network made it with Flanneld.

To deploy it use:

```
kubectl create -f _jupyterhub_yaml_name_.yaml
```
