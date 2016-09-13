This wiki page explains setting up a cluster with One master node and multiple worker nodes using the docker-multinode project: https://github.com/kubernetes/kube-deploy/tree/master/docker-multinode

A master node includes the following containers:
* a kubelet agent
* an api server
* a controller
* a pod scheduler
* a service proxy (which loadbalances across the pods to which the service subscribes via its label selector)
* a flannel endpoint 
* an etcd datastore

A worker node only includes:
* a kubelet agent
* a service proxy
* a flannel endpoint



### Launching openstack machine instances via nova

It is important that in the topology of each test setup, the different openstack instances run on different physical machines. These instances include the various nodes of the system under test as well as the node(s) that run the YCSB benchmark.

To ensure that the topology meets this criteria, we have used the following nova commands to ensure that different kube-workers, kube-master and ycsb benchmark run on different hosts. These nova commands require admin rights or the administrator of the openstack cloud needs to associate user rights to these commands.

```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c8m8 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet4 kube-master
```
```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c1m1 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet6 kube-worker-1
```

```
nova show kube-master | grep OS-EXT-SRV-ATTR:host
```

```
nova show ycsb-2 | grep OS-EXT-SRV-ATTR:host
```



```
for i in `seq 1 4`; do echo $i; nova show kube-worker-$i | grep OS-EXT-SRV-ATTR:host; done
```

### Bootstrapping the master

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install git
git clone https://github.com/eddytruyen/containers_on_openstack
git clone https://github.com/kubernetes/kube-deploy
sudo su # execute the following as root
export K8S_VERSION=v1.2.6
export MASTER_IP=172.17.x.y
cd containers_on_openstack
./kubernetes-docker-multi-node-install-master.sh

#execute the following only the first time
export KUBECTL_VERSION=v1.2.6
./getkubectl.sh
kubectl get nodes
```


### Adding a worker node

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install git
git clone https://github.com/eddytruyen/containers_on_openstack
git clone https://github.com/kubernetes/kube-deploy
sudo su # execute the following as root
export K8S_VERSION=v1.2.6
export MASTER_IP=172.17.x.y
cd containers_on_openstack
./kubernetes-docker-multi-node-install-worker.sh
```

### Clean reinstall
A clean reinstall of a master of worker node is necessary in case of an insurmountable configuration error ((e.g. Docker daemon problem, flannel problem, etcd problem, kubernetes problem).

First you purge the docker en kubernetes installation

```
sudo su # execute the following as root
cd containers_on_openstack
./kubernetes-clean-install-pre-reboot.sh
reboot
```

After reboot you reinstall docker and kubernetes.

IMPORTANT: If you want to reconnect to existing kubernetes workers that were running before the error occurred, you have to answer NO to the following question: `Do you want to clean /var/lib/kubelet? [Y/n]`.  

```
sudo su
export K8S_VERSION=v1.2.6
export MASTER_IP=172.17.x.y
cd containers_on_openstack
./kubernetes-docker-multi-node-install-[master/worker].sh
```

