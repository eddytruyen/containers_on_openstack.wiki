This wiki page explains setting up a cluster with One master node and multiple worker nodes using the docker-multinode project: https://github.com/eddytruyen/kube-deploy/blob/master/docker-multinode/README.md#overview

All code only works for ubuntu trusty 14.04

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
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c2m4 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet6 kube-worker-1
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
apt-get update
apt-get install -y git
git clone https://github.com/eddytruyen/containers_on_openstack
git clone https://github.com/eddytruyen/kube-deploy
export MASTER_IP=172.17.13.152
export K8S_VERSION=v1.4.8
echo export MASTER_IP=172.17.13.152 >> ~/.bashrc
echo export K8S_VERSION=v1.4.8 >> ~/.bashrc
cd containers_on_openstack/docker_1.12
./kubernetes-docker-multi-node-install-master.sh
```

### Adding a worker node

```
apt-get update
apt-get install -y git
git clone https://github.com/eddytruyen/containers_on_openstack
git clone https://github.com/eddytruyen/kube-deploy
export MASTER_IP=172.17.13.152
export K8S_VERSION=v1.4.8
echo export MASTER_IP=172.17.13.152 >> ~/.bashrc
echo export K8S_VERSION=v1.4.8 >> ~/.bashrc
cd containers_on_openstack/docker_1.12
./kubernetes-docker-multi-node-install-worker.sh
```

### Only for docker 1.12 and beyond
(Docker 1.12 changed its default firewall configuration to a more protective mode. Therefore to allow connections to services in Kubernetes, make sure to run the following command on each master and worker node in a non-root user session.

```
sudo iptables -P FORWARD ACCEPT
``` 

### Clean reinstall
A clean reinstall of a master or worker node is necessary in case of an insurmountable configuration error ((e.g. Docker daemon problem, flannel problem, etcd problem, kubernetes problem).

First you purge the docker and kubernetes installation

```
sudo su # execute the following as root
cd containers_on_openstack/docker_1.12
./kubernetes-clean-install-pre-reboot.sh
reboot
```

After reboot you reinstall docker and kubernetes.

IMPORTANT: If you want to reconnect to existing kubernetes workers that were running before the error occurred, you have to answer NO to the following question: `Do you want to clean /var/lib/kubelet? [Y/n]`.  

```
sudo su
export K8S_VERSION=v1.4.8
export MASTER_IP=172.17.13.152
cd containers_on_openstack
./kubernetes-docker-multi-node-install-[master/worker].sh
```

