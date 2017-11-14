#### In this guide we will install and create the necessary infrastructure for deploying jovial.
Most of the instructions here are from the official [Kubernetes Docs](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/), if you don't understand something you can search there.
## Installing Kubernetes software
### Checks before you begin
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