## Checks before you begin
* All machines are running CentOS 7 with a kernel 3.10.0-123.20.1.el7.x86_64
* All machines can see each other through the network (public or private network is fine)
* If you are using virtual machines:
  * Verify that the `MAC address` and `product_uuid` are unique for every machine.
    * You can get the `MAC address` of the network interfaces using the command `ip link` or `ifconfig -a`
    * The `product_uuid` can be checked by using the command `cat /sys/class/dmi/id/product_uuid`
* The following ports are open on the machines:

For the master node:

| Port | Purpose |
| --- | --- |
|6443| Kubernetes API server |
|2379-2380 | etcd server client API |
|10250 | Kubelet API |
|10251 | kube-scheduler |
|10252 | kube-controller-manager |
|10255 | Read-only Kubelet API (Heapster) |

For the workers nodes:

| Port | Purpose |
| --- | --- |
|10250 | Kubelet API |
|10255 | Read-only Kubelet API (Heapster) |
|30000-32767 | Default port range for NodePort Services |

**The following steps must be done in all of the nodes of the cluster, master and workers**

## Installing docker

#### Installing the `docker-ce` repository

NOTE: We will setup docker with the `devicemapper` storage driver, there is an active [issue](https://github.com/ChileanVirtualObservatory/jovial.chivo.cl/issues/16) for changing this to `overlay2`

1. `yum install yum-utils device-mapper-persistent-data lvm2`
2. `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

#### Installing `docker-ce`

NOTE: We use the `17.06.1` version of docker, other versions *might work*, but have not yet been tested and verified by the Jovial team.

1. `yum install docker-ce-17.06.1.ce-1.el7.centos`
2. `systemctl start docker`
3. Check that the docker daemon is running: `systemctl status docker`
4. If there is no problems you can enable the daemon: `systemctl enable docker`

## Installing kubeadm, kubelet and kubectl

#### Adding the kubernetes repository

Create the file `/etc/yum.repos.d/kubernetes.repo` with the following contents:

```
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
```

#### Install kubernetes

NOTE: We use the `1.8.0` version of kubernetes, other versions *might work*, but have not yet been tested and verified by the Jovial team.

1. `yum install kubectl-1.8.0-0 kubeadm-1.8.0-0 kubelet-1.8.0-0`
2. Stop the service for reconfiguration: `systemctl stop kubelet`

#### Reconfigure the `kubelet` service

Open the file `/etc/systemd/system/kubelet.service.d/10-kubeadm.conf` and change the following:

1. `--cgroup-driver=systemd` to `--cgroup-driver=cgroupfs`
2. Add the line `Environment="KUBELET_EXTRA_ARGS=--fail-swap-on=false"` before `ExecStart=`

Finally start the service: `systemctl start kubelet` and check that the service is correctly running: `systemctl status kubelet`

#### System configuration

1. By default docker sets the default policy of the `FORWARD` table to `DROP`, which causes problems of communication between kubernetes services and pods. Change the default policy to `ACCEPT`: `iptables -P FORWARD ACCEPT`

2. Enable the `net.bridge.bridge-nf-call-iptables`:

Create the file `/etc/sysctl.d/kube.conf` and add the following:
```
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
```

Run the command `sysctl --system` to update the system configuration

3. After all this steps you can enable the services: `systemctl enable docker` and `systemctl enable kubelet`

---

The kubelet is now restarting every few seconds, as it waits in a crashloop for kubeadm to tell it what to do.