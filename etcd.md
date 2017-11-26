
### etcd 

etcd is a distributed reliable key-value store for the most critical data of a distributed system.

To avoid issues with kubernetes and Docker. We recommend using the package from the repositories

#### Clustering

As we know the cluster members, their addresses and the size of the cluster before starting, we can use an offline bootstrap configuration by setting the initial-cluster flag. For more information please go to [official documentation](https://github.com/coreos/etcd/blob/master/Documentation/op-guide/clustering.md#etcd-discovery). 


#### Recovering 

The instructions in the main documentation are a bit confused, but there is a good [documentation](https://coreos.com/etcd/docs/latest/etcd-live-cluster-reconfiguration.html#change-etcd-cluster-size)

Create a backup directory:

``` 
$ sudo mkdir /var/lib/etcd_backup
```

Save a snapshot of the database to /var/lib/etcd_backup/backup.db:
``` 
ETCDCTL_API=3 etcdctl snapshot save /var/lib/etcd_backup/backup.db
``` 

Restore the snapshot file into a new member directory /var/lib/etcd_backup/etcd:

``` 
$ sudo ETCDCTL_API=3 /opt/bin/etcdctl snapshot --data-dir /var/lib/etcd_backup/etcd restore backup.db \
   --name new-demo-etcd-1 \
   --initial-cluster new-demo-etcd-1=http://10.240.0.1:2380
   --initial-cluster-token new-etcd-cluster-1 \
   --initial-advertise-peer-urls http://10.240.0.1:2380
``` 

Remove the obsolete directory:
```   
$ sudo rm -rf /var/lib/etcd
``` 

Move the restored member directory to /var/lib/etcd:

``` 
 $ sudo mv /var/lib/etcd_backup/etcd /var/lib/
``` 

Set the etcd user permissions:

``` 
  $ sudo chown etcd -R /var/lib/etcd
``` 

Start the etcd member service:

``` 
  $ sudo systemctl start etcd
``` 