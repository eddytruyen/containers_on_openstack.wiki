# Overview of our test setup

We have five mongodb replication sets deployed, each of which are running as different kind of clusters: A kubernetes cluster, a docker swarm cluster, a replication set based on separate mongodb containers, a highly-available and highly automated kubernetes cluster, and as the baseline a natively deployed mongo replication set. 
We have a benchmark instance that runs various workloads across these different five clusters. 

# Summary of topology requirements
It is important that in the topology of each cluster, the different openstack instances run on different physical machines, called droplets. These instances include the various nodes of the system under test as well as the node(s) that run the YCSB benchmark. 

It is also important that different clusters are scheduled on the same set of droplets to ensure a fair comparison.

To check that the topology meets these 2 criteria, we have used the following nova commands to ensure that different workers, and benchmark machines run on different hosts. These nova commands require admin rights or the administrator of the openstack cloud needs to associate user rights to these commands.

```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c2m2 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet4 kube-master
```
```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c2m2 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet6 kube-worker-1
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


# Overview of the clusters

## Kubernetes cluster

We have a Kubernetes cluster with one master instance and 4 worker instances. Worker instances run on differrent physical machines, called droplets, of the underlying openstack cloud (see above section).  
We have chosen to place the cluster master not on an additional separate droplet to ensure a fair comparison with the baseline version that only requires as many droplets as there are mongodb processes in the replication set:  

```
$ nova show kube-master | grep OS-EXT-SRV-ATTR:host
| OS-EXT-SRV-ATTR:host                 | droplet2   
eddy@durden ~
$ for i in `seq 1 4`;do echo kube-worker-$i; nova show kube-worker-$i | grep OS-EXT-SRV-ATTR:host; done
kube-worker-1
| OS-EXT-SRV-ATTR:host                 | droplet2                                                                   |
kube-worker-2
| OS-EXT-SRV-ATTR:host                 | droplet5                                                                   |
kube-worker-3
| OS-EXT-SRV-ATTR:host                 | droplet8                                                                   |
kube-worker-4
| OS-EXT-SRV-ATTR:host                 | droplet6 
```

The kube-master and different kube-workers are of different flavors. Possible flavors are 

```
$ nova flavor-list
+--------------------------------------+----------+-----------+------+-----------+------+-------+-------------+-----------+
| ID                                   | Name     | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
+--------------------------------------+----------+-----------+------+-----------+------+-------+-------------+-----------+
| 0823ef95-10e0-43bf-a1dd-82665adf0f23 | c4m4     | 4096      | 50   | 0         |      | 4     | 1.0         | True      |
| 268799d5-25c2-411b-9003-164d56b42d44 | c4m2     | 2048      | 50   | 0         |      | 4     | 1.0         | True      |
| 4f890fbd-f3e3-40d5-becc-b61f2907f398 | c1m0.5   | 512       | 50   | 0         |      | 1     | 1.0         | True      |
| 821ffeb0-6053-4bce-99f6-34cc1edc798d | c8m8     | 8192      | 50   | 0         |      | 8     | 1.0         | True      |
| 8bf0abf7-dd05-4977-962a-530fd09362cf | c4m8     | 8192      | 50   | 0         |      | 4     | 1.0         | True      |
| 9fe510d9-ed80-4fbf-9f01-fd2e8aedf9b5 | c16m8    | 8192      | 50   | 0         |      | 16    | 1.0         | True      |
| a1d6990c-456b-43ac-8ca0-79724f24aa84 | c16m16   | 16384     | 50   | 0         |      | 16    | 1.0         | True      |
| a5266331-5df2-4afb-b1cc-d1f9a7de574c | c2m2     | 2048      | 50   | 0         |      | 2     | 1.0         | True      |
| a9b23cac-7522-40e7-aa72-8d0ca61ea6f9 | c1m1     | 1024      | 50   | 0         |      | 1     | 1.0         | True      |
| a9ca9d16-ee1e-4dd5-b828-f3a21a75ddeb | c1m0.5d1 | 512       | 1    | 0         |      | 1     | 1.0         | True      |
| b621a791-234b-4f79-ad57-b335f109777a | c8m16    | 16384     | 50   | 0         |      | 8     | 1.0         | True      |
| ee1500d0-ee92-4640-9186-308ac46d410f | c2m4     | 4096      | 50   | 0         |      | 2     | 1.0         | True      |
| fb8f592d-c13c-4f08-b621-bde134d175e5 | c8m32    | 32768     | 50   | 0         |      | 8     | 1.0         | True      |
+--------------------------------------+----------+-----------+------+-----------+------+-------+-------------+-----------+
```

We have configured flavors for the Kubernetes cluster instances as c2m2

```
nova show kube-master | grep flavor
| flavor                               | c2m2


$ for i in `seq 1 4`;do echo kube-worker-$i; nova show kube-worker-$i | grep flavor;  done    kube-worker-1
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
kube-worker-2
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
kube-worker-3
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
kube-worker-4
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c) 

```

## Docker Swarm cluster

We have a Docker Swarm* cluster with one master instance and 4 worker instances. To achieve the most fair comparison with the Kubernetes cluster, these instances are configured in exactly the same manner as the kubernetes cluster.
For example, they are deployed on the same set of physical machines as the Kubernetes instances:

```
eddy@durden ~
$ nova show docker-master | grep OS-EXT-SRV-ATTR:host
| OS-EXT-SRV-ATTR:host                 | droplet2  

eddy@durden ~
$ for i in `seq 1 4`; do nova show docker-worker-$i | grep OS-EXT-SRV-ATTR:host; done
| OS-EXT-SRV-ATTR:host                 | droplet5                                                     |
| OS-EXT-SRV-ATTR:host                 | droplet8                                                     |
| OS-EXT-SRV-ATTR:host                 | droplet2                                                     |
| OS-EXT-SRV-ATTR:host                 | droplet6                                                     |

```

## Native Mongodb cluster

As a base line we have a replication set of **native mongodb **instances deployed on separate openstack instances. Again they are deployed on the same set of droplets as the worker from the other clusters and have the same flavor configuration:

```
$ for i in `seq 1 4`; do echo mongodb-$i; nova show mongodb-$i | grep flavor; done
mongodb-1
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
mongodb-2
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
mongodb-3
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)                  |
mongodb-4
| flavor                               | c2m2 (a5266331-5df2-4afb-b1cc-d1f9a7de574c)

$ for i in `seq 1 4`; do echo mongodb-$i; nova show mongodb-$i | grep host; done
mongodb-1
| OS-EXT-SRV-ATTR:host                 | droplet5                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | droplet5.cs.kuleuven.be.                                     |
| hostId                               | 961bec4d02d40f816c87e2e3d0956bbae7c51420dfaef3e53fb9e320     |
mongodb-2
| OS-EXT-SRV-ATTR:host                 | droplet8                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | droplet8.cs.kuleuven.be.                                     |
| hostId                               | fcf27cb656f6b1276d16f12c09f0107eaa55abb75efeeae7c67093d7     |
mongodb-3
| OS-EXT-SRV-ATTR:host                 | droplet2                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | droplet2.cs.kuleuven.be.                                     |
| hostId                               | 29ed2d8018847da1c7e60dfbee0ca64c7b5960e40960bccd2ab53a74     |
mongodb-4
| OS-EXT-SRV-ATTR:host                 | droplet6                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | droplet6.cs.kuleuven.be.                                     |
| hostId                               | 25a0efb4b1ee3d4aaed5daebbb819d92c033929ff9ff694328d04e4b     |
```

## Replication set of three Docker-only instances of flavor c2m2 and one Docker-only instance of flavor c2m2

```
$ for i in `seq 1 4`; do echo $i; nova show mongodb-docker-$i | grep OS-EXT-SRV-ATTR:host; done
1
| OS-EXT-SRV-ATTR:host                 | droplet8                                                     |
2
| OS-EXT-SRV-ATTR:host                 | droplet5                                                     |
3
| OS-EXT-SRV-ATTR:host                 | droplet2                                                     |
4
| OS-EXT-SRV-ATTR:host                 | droplet6
```



## Juju-provided kubernetes cluster

```
$ for i in `seq 1 4`; do echo $i; nova show juju-worker-$i | grep OS-EXT-SRV-ATTR:host; done
1
| OS-EXT-SRV-ATTR:host                 | droplet8                                                     |
2
| OS-EXT-SRV-ATTR:host                 | droplet5                                                     |
3
| OS-EXT-SRV-ATTR:host                 | droplet2                                                     |
4
| OS-EXT-SRV-ATTR:host                 | droplet6

$ nova show juju-etcd-1 | grep OS-EXT-SRV-ATTR:host                             
| OS-EXT-SRV-ATTR:host                 | droplet4     
```


## Summary of all instances:

```
$ nova list
+--------------------------------------+--------------------------+--------+------------+-------------+-----------------------------------------+
| ID                                   | Name                     | Status | Task State | Power State | Networks                                |
+--------------------------------------+--------------------------+--------+------------+-------------+-----------------------------------------+
| 12dea1d7-357e-4912-b9be-b64c92c24025 | YCSB-2                   | ACTIVE | -          | Running     | eddy_lab=172.17.13.212, 192.168.104.119 |
| 11fdd56b-317e-4852-a4be-45e402c14bbb | docker-master            | ACTIVE | -          | Running     | eddy_lab=172.17.13.55                   |
| 3d064832-209c-4b21-9e45-4eb4cb084f82 | docker-worker-1          | ACTIVE | -          | Running     | eddy_lab=172.17.13.49                   |
| 7ab20626-d05c-4e6e-9370-ce86d67ede71 | docker-worker-2          | ACTIVE | -          | Running     | eddy_lab=172.17.13.50                   |
| d61a609e-4698-452b-9039-0f1ed99e7147 | docker-worker-3          | ACTIVE | -          | Running     | eddy_lab=172.17.13.51                   |
| 9e4247f4-a845-457f-8efe-67b866140bc9 | docker-worker-4          | ACTIVE | -          | Running     | eddy_lab=172.17.13.54                   |
| fcc28c69-a044-44bd-bf82-18a5f697fd68 | juju-deployer            | ACTIVE | -          | Running     | eddy_lab=172.17.13.56                   |
| 8f3864dd-2a33-4eba-bae8-6b5d781a559e | juju-etcd-1              | ACTIVE | -          | Running     | eddy_lab=172.17.13.119, 192.168.104.109 |
| babe13fa-fadf-4f42-bd70-8e54ddaffc1a | juju-openstack-machine-0 | ACTIVE | -          | Running     | eddy_lab=172.17.13.110, 192.168.104.169 |
| 0552d1a4-c26a-4527-8fd8-6449f71a9de1 | juju-worker-1            | ACTIVE | -          | Running     | eddy_lab=172.17.13.111, 192.168.104.158 |
| 01bf7d7e-5981-423b-bdcf-0ec33f9a840f | juju-worker-2            | ACTIVE | -          | Running     | eddy_lab=172.17.13.112, 192.168.104.127 |
| 7a4495e3-352a-49d6-9407-aef8243075ed | juju-worker-3            | ACTIVE | -          | Running     | eddy_lab=172.17.13.115, 192.168.104.115 |
| f57942bb-64a5-4574-941b-848ae1aff3fa | juju-worker-4            | ACTIVE | -          | Running     | eddy_lab=172.17.13.121, 192.168.104.161 |
| a36ddb8d-3e6f-49d5-89a4-b975b026368f | kube-master              | ACTIVE | -          | Running     | eddy_lab=172.17.13.43                   |
| c818bcee-d805-4b93-b6fd-47df521019ee | kube-worker-1            | ACTIVE | -          | Running     | eddy_lab=172.17.13.46                   |
| b09f1f45-d75f-4e67-b43a-4776221281ca | kube-worker-2            | ACTIVE | -          | Running     | eddy_lab=172.17.13.44                   |
| b17e1f7a-d755-440c-adbd-d4365e161d14 | kube-worker-3            | ACTIVE | -          | Running     | eddy_lab=172.17.13.45                   |
| f5d7f4ef-155f-4fe6-ad29-07645531c2ad | kube-worker-4            | ACTIVE | -          | Running     | eddy_lab=172.17.13.47                   |
| b4367482-15b4-4301-8e85-0c06e176311a | mongodb-1                | ACTIVE | -          | Running     | eddy_lab=172.17.13.172, 192.168.104.159 |
| d58ed49b-0214-48ae-bd87-fb434683999e | mongodb-2                | ACTIVE | -          | Running     | eddy_lab=172.17.13.173, 192.168.104.108 |
| bf78e461-b16c-45c9-abc6-883ed9daf876 | mongodb-3                | ACTIVE | -          | Running     | eddy_lab=172.17.13.48                   |
| fc850854-f426-4785-9ff4-b68d38992798 | mongodb-4                | ACTIVE | -          | Running     | eddy_lab=172.17.13.52                   |
| 39d120cd-3a12-457d-b377-fe8cd576ada4 | mongodb-docker-1         | ACTIVE | -          | Running     | eddy_lab=172.17.13.122                  |
| 30e6fb97-4bbf-4a98-8dc0-f6dd02c28761 | mongodb-docker-2         | ACTIVE | -          | Running     | eddy_lab=172.17.13.123                  |
| 8dc2aecc-98c6-411d-aa5f-01cc311081f5 | mongodb-docker-3         | ACTIVE | -          | Running     | eddy_lab=172.17.13.11                   |
| f0de6781-86f6-40f9-bdf6-a758570e3ae9 | mongodb-docker-4         | ACTIVE | -          | Running     | eddy_lab=172.17.13.53                   |
+--------------------------------------+--------------------------+--------+------------+-------------+-----------------------------------------+
```

# Installation procedure of clusters

## Prerequisite actions on all machines

Install git on all these machines, clone the containers_on_openstack project, and upgrade ubuntu trusty to the latest version:

Run concurrently for all machines i :  
```
ssh -tA ubuntu@172.17.13.$i 'sudo apt-get update; sudo apt-get install git -y; git clone https://github.com/eddytruyen/containers_on_openstack; sudo apt-get dist-upgrade -y; sudo reboot'; done
```

## Installation of Kubernetes cluster

At the time of writing this, the latest stable release of kubernetes is 1.2.4, but there is a serious bug in the hyperkube binary that we use for setting up the kubernetes cluster.  That's why we test a more stable version of Kubernetes: v1.1.7, which is the last major release of version 1.1 Look here for more details: https://github.com/eddytruyen/containers_on_openstack/wiki/Deploying-a-kubernetes-cluster-with-one-master-and-multiple-workers#bug-in-kubernetes-123


We have followed the procedure as explained in http://kubernetes.io/docs/getting-started-guides/docker-multinode/.

To automate the procedure, we have provided some scripts in the containers_on_openstack directory

For all the kubernetes machines: login as root, add to the .bashrc file in /root  the following environement variables

```
export K8S_VERSION=1.1.7
export FLANNEL_VERSION=0.5.5
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=false
export MASTER_IP=IP of Master node.
export REGISTRY=gcr.io/google_containers
export ARCH=amd64
export VERSION=v1.1.7
```

Then clone the kube-deploy repository in your HOME DIR

```
git clone https://github.com/kubernetes/kube-deploy/
```
Copy the master.sh and worker.sh scripts from directory ~/containers_on_openstack into directory ~/kube-deploy/docker-multinode/: `cp master.sh worker.sh ~/kube-deploy/docker-multinode`
These scripts are basically the scripts from version 1.1.7, changed with all the improvements of the same scripts from the latest stable version at the time of writing, version 1.2.4. 
These scripts are also changed with an additional environment variable that refers to the registry from where hyperkube should be pulled. 


Then install the master as follows: execute `cd containers_on_openstack; ./kubernetes-docker-multi-node-install-master.sh` as root

To add a worker node execute `cd containers_on_openstack; ./kubernetes-docker-multi-node-install-worker.sh` as root

Download the kubectl commandlinetool of Kubernetes:

```
$ wget http://storage.googleapis.com/kubernetes-release/release/v${K8S_VERSION}/bin/linux/amd64/kubectl
$ chmod 755 kubectl
$ PATH=$PATH:`pwd`
```

You can now get an overview of the nodes in the kubernetes cluster by executing the `kubectl get nodes` command:
```
ubuntu@kube-master:~$ kubectl get nodes
NAME            STATUS    AGE
kube-master     Ready     14h
kube-worker-1   Ready     14h
kube-worker-2   Ready     14h
kube-worker-3   Ready     13h
kube-worker-4   Ready     13h
```
To get information on some of the application services deployed, execute `kubectl get services`
```
ubuntu@kube-master:~$ kubectl get services -l name=mongo -o yaml
apiVersion: v1
items:
- apiVersion: v1
  kind: Service
  metadata:
    creationTimestamp: 2016-05-14T12:50:28Z
    labels:
      name: mongo
    name: mongo
    namespace: default
    resourceVersion: "722"
    selfLink: /api/v1/namespaces/default/services/mongo
    uid: 6f852b33-19d2-11e6-97d9-fa163e1fdbb4
  spec:
    clusterIP: 10.0.0.27
    ports:
    - nodePort: 32109
      port: 27017
      protocol: TCP
      targetPort: 27017
    selector:
      name: mongo
    sessionAffinity: None
    type: NodePort
  status:
    loadBalancer: {}
kind: List
metadata: {}
```

## Installation of Docker Swarm cluster

A good tutorial to setup docker Swarm is the following: https://www.upcloud.com/support/how-to-configure-docker-swarm/

On the master node, export an environment variable of MASTER_IP in .bashrc. This variable is the IP address of the master
Then to install the master (called Swarm manager), first install docker-engine: `cd containers_on_openstack; ./dockerinstall`. Then execute `./swarm-installmanager.sh`

Then to install the worker instances, login in each instance. Export the environment variable MASTER_IP pointing to the master address. Also export the environment variable CONSUL_IP pointing to the same pointer address
First install docker-engine `cdcontainers_on_openstack; ./dockerinstall`. Then execute `./swarm-installworker.sh` 

Run the `docker info` command to get an overview of the swarm nodes:

```
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 info
Containers: 8
 Running: 4
 Paused: 0
 Stopped: 4
Images: 4
Server Version: swarm/1.2.2
Role: primary
Strategy: spread
Filters: constraint
Nodes: 4
 docker-worker-1: 172.17.13.49:2375
  └ ID: GACJ:Y6DF:AFTQ:3ZQP:IY5N:ZGMF:7FKQ:2JNJ:KNGS:GS43:4YHJ:VO3V
  └ Status: Healthy
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 2.053 GiB
  └ Labels: NodeIP=172.17.13.49, executiondriver=, kernelversion=3.13.0-86-generic, operatingsystem=Ubuntu 14.04.4 LTS, storagedriver=aufs
  └ Error: (none)
  └ UpdatedAt: 2016-05-14T23:46:35Z
  └ ServerVersion: 1.11.1
 docker-worker-2: 172.17.13.50:2375
  └ ID: A3NH:N4ZN:FD3T:FDVE:MN5Q:SBNY:4DTM:3S7E:YVVO:UZZQ:4POW:OCLI
  └ Status: Healthy
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 2.053 GiB
  └ Labels: NodeIP=172.17.13.50, executiondriver=, kernelversion=3.13.0-86-generic, operatingsystem=Ubuntu 14.04.4 LTS, storagedriver=aufs
  └ Error: (none)
  └ UpdatedAt: 2016-05-14T23:46:17Z
  └ ServerVersion: 1.11.1
 docker-worker-3: 172.17.13.51:2375
  └ ID: RD46:INYA:5GVJ:VIGP:AH6M:ARZL:VHVM:TX5J:LFQU:WFIK:MVKH:2VHK
  └ Status: Healthy
  └ Containers: 2
  └ Reserved CPUs: 0 / 2
  └ Reserved Memory: 0 B / 2.053 GiB
  └ Labels: NodeIP=172.17.13.51, executiondriver=, kernelversion=3.13.0-86-generic, operatingsystem=Ubuntu 14.04.4 LTS, storagedriver=aufs
  └ Error: (none)
  └ UpdatedAt: 2016-05-14T23:45:44Z
  └ ServerVersion: 1.11.1
 docker-worker-4: 172.17.13.54:2375
  └ ID: IF23:72UR:6GVE:AFKO:X2SD:UU2P:YCVE:LU5V:3NE3:AJ5T:TA3Z:3DDJ
  └ Status: Healthy
  └ Containers: 2
  └ Reserved CPUs: 0 / 1
  └ Reserved Memory: 0 B / 1.019 GiB
  └ Labels: NodeIP=172.17.13.54, executiondriver=, kernelversion=3.13.0-86-generic, operatingsystem=Ubuntu 14.04.4 LTS, storagedriver=aufs
  └ Error: (none)
  └ UpdatedAt: 2016-05-14T23:46:27Z
  └ ServerVersion: 1.11.1
Plugins:
 Volume:
 Network:
Kernel Version: 3.13.0-86-generic
Operating System: linux
Architecture: amd64
CPUs: 7
Total Memory: 7.177 GiB
Name: 9d3f413b0ddd
Docker Root Dir:
Debug mode (client): false
Debug mode (server): false
WARNING: No kernel memory limit support 
```


## Installation of highly available and automated kubernetes cluster.

See: https://github.com/eddytruyen/containers_on_openstack/wiki/Deploying-a-highly-available-kubernetes-cluster-via-juju.

# The Cassandra case

## Deployment of one cassandra process

#### Deployment in Docker swarm

```
 docker -H ${MASTER_IP}:4000 run  --cpu-shares=2 --memory=4g -v /data/db/:/var/lib/cassandra -d -P --net=host cassandra:2.0
```

# The Mongodb case

We distinguish between two experiments. In the first experiment we deploy a single mongodb process without replication  on a single node within each of the three different clusters. We also deploy a mongodb process on the `mongodb-docker` instance.  In the second experiment we deploy a replication set in the three cluster setups.


## Deployment of one mongodb process
We use the openstack instances with flavor `c2m2` for running this type of process.

#### Deployment in Kubernetes
On instance `kube-master`, execute the following commands for deploying a single mongodb container on `kube-worker-4`.

```
cd containers_on_openstack/kube-yaml-files-of-services/mongo
kubect label node kube-worker-4 mongodbHost="true"
kubectl create -f mongo-service.yaml
kubectl create -f mongodb_hostPathVolume.yaml
```

In the highly available and automated Kubernetes cluster, a very similar procedure is followed: On a random node of the kubernetes cluster, execute the following commands for deploying a single mongodb container on `juju-machine-6'

```
cd containers__on_openstack/kube-yaml-files-of-services/mongo
kubect label node <IP address of juju-machine-6> mongodbHost="true"
kubectl create -f mongo-service.yaml
kubectl create -f mongodb_hostPathVolume.yaml
```


#### Deployment in Docker Swarm
On instance `docker-master` execute the following commands

```
 docker -H ${MASTER_IP}:4000 run -p 27017:27017  --cpu-shares=2 --name some-mongo -v /data/db:/data/db -d mongo:3.2.4  --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```


## Deployment of a mongo replication set 

We install a replication set on three worker nodes with a `c2m2` flavor 

#### Deployment in Kubernetes
The replication set will be deployed on instances `kube-worker-1`, 
`kube-worker-2`and `kube-worker-3`. 

To do this, execute the following commands on instance `kube-master`:

```
cd containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset
for i in `seq 1 3`; do kubectl label node kube-worker-$i mongodbHost-$i="true"; done
for i in `seq 1 3`; do kubectl create -f mongo-service-$i.yaml; kubectl create -f mongo-controller-$i.yaml; done
```


Open the file `~/containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset/rs-initiate-command-Containerport` and modify the host fields to the IP addresses of `kube-worker-1`, `kube-worker-2` and `kube-worker-3`

Then open a mongo shell to one one of the instances 

```
docker run -it mongo bash
root@06fd91ef3dca: #~ mongo -host <IP of one of the worker nodes>
MongoDB shell version: 3.2.4
connecting to: 172.17.13.44:27017/test
Server has startup warnings:
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
> 
```

And copy the content from the rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "172.17.13.46",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "172.17.13.44",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "172.17.13.45",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           }
...      ],
...      "settings" : {
...               "chainingAllowed" : true,
...               "heartbeatIntervalMillis" : 2000,
...               "heartbeatTimeoutSecs" : 10,
...               "electionTimeoutMillis" : 10000
...         }
...
... });


RSO PRIMARY>

```

On the highly available and automated kubernetes cluster, a very similar procedure is followed. The replication set will be deployed on instances `juju-machine-3', `juju-machine-4`, `juju-machine-5'. To do this, execute on the a random node of the kubernetes cluster the following commands:

```
cd containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset
kubectl get nodes
kubectl label node <Node name of juju-worker-1> mongodbHost-1="true"
kubectl label node <Node name of juju-worker-2> mongodbHost-2="true"
kubectl label node <Node name of juju-worker-3> mongodbHost-3="true"

for i in `seq 1 3`; do kubectl create -f mongo-service-$i.yaml; kubectl create -f mongo-controller-$i.yaml; done
```

Also open the file `rs-initiate-command-Containerport` in directory containers_on_openstack\kube-yaml=files=of-services\mongo\replicaset` and modify the host fields to the IP addresses of your worker nodes. 

Then open a mongo shell to one one of the instances and copy and paste the rs-initiate-command there in the same way as above


#### Deployment in Swarm

The replication set will be deployed on instances `docker-worker-1`, `docker-worker-2` and `docker-worker 3`.

To do this run on `docker-master` the following commands.
```
docker -H ${MASTER_IP}:4000 run -p 27017:27017 --cpu-shares=2 --name mongo-worker-1 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0

docker -H ${MASTER_IP}:4000 run -p 27017:27017 --cpu-shares=2 --name mongo-worker-2 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0

docker -H ${MASTER_IP}:4000 run -p 27017:27017 --cpu-shares=2 --name mongo-worker-3 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0

```
Open the file `~/containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset/rs-initiate-command-Containerport` and modify the host fields to the IP addresses of `docker-worker-1`, `docker-worker-2` and `docker-worker-3`

Then open a mongo shell:

```
docker run -it mongo bash
root@06fd91ef3dca: #~ mongo -host <IP of one of the worker nodes>
MongoDB shell version: 3.2.4
connecting to: 172.17.13.44:27017/test
Server has startup warnings:
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
> 
```

And copy the content from the rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "172.17.13.49",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "172.17.13.50",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "172.17.13.51",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           }
...      ],
...      "settings" : {
...               "chainingAllowed" : true,
...               "heartbeatIntervalMillis" : 2000,
...               "heartbeatTimeoutSecs" : 10,
...               "electionTimeoutMillis" : 10000
...         }
...
... });


RSO PRIMARY>

```

#### Deployment in Docker-only machines 
On three instances `mongodb-docker-1` to `mongodb-docker-3`, execute the following docker command

```
docker run -p 27017:27017 --name mongo-worker-1 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```

Open the file `~/containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset/rs-initiate-command-Containerport` and modify the host fields to the IP addresses of `docker-mongodb-1`, `docker-mongodb-2` and `docker-mongodb-3`

Then open a mongo shell to one one of the instances 

```
docker run -it mongo bash
root@06fd91ef3dca: #~ mongo -host <IP of one of the worker nodes>
MongoDB shell version: 3.2.4
connecting to: 172.17.13.44:27017/test
Server has startup warnings:
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
> 
```

And copy the content from the rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "172.17.13.46",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "172.17.13.44",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "172.17.13.45",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           }
...      ],
...      "settings" : {
...               "chainingAllowed" : true,
...               "heartbeatIntervalMillis" : 2000,
...               "heartbeatTimeoutSecs" : 10,
...               "electionTimeoutMillis" : 10000
...         }
...
... });


RSO PRIMARY>

```




## Installing resource consumption metrics suite at the machines

This was done using sysstat package:

```
sudo apt-get install sysstat
```
How to configure this package can be found here: http://www.leonardoborda.com/blog/how-to-configure-sysstatsar-on-ubuntudebian/


Automated scripts for installing and configuring sysstat are available in directory containers_on_openstack 
First execute `./sysstat_install`, then execute `sudo su`, then execute `./configure_sysstat`. To start or stop sysstat
execute `./start_sysstat` and `./stop_sysstat`. respectively. 

 
Usage of sar for analysis of results
http://bencane.com/2012/07/08/sar-sysstat-linux-performance-statistics-with-ease/

Use `sar -r ` and `sar` for memory and cpu utilisation stats, respectively

## Installing and running the YCSB benchmark

On instance YCSB-2 you can install the YCSB java source code, or you can deploy a docker container.

Java source code: 

```
git clone https://github.com/brianfrankcooper/YCSB.git
sudo apt-get install default-jre default-jdk
sudo apt-get install maven
cd YCSB
mvn clean install
```

You can also run a docker container of the YCSB benchmark

```
$docker run -it decomads/ycsb
root464 # cd /root/YCSB
root464 #  ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb
```

#### Running a mongo-workload
```
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb
```

#### Running a cassandra workload 

First you have to manually set up the YCSB database: see https://github.com/brianfrankcooper/YCSB/tree/master/cassandra2

Running a workload
```
./bin/ycsb load cassandra2-cql -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p hosts="docker-worker-4"
```



## Troubleshooting

### Clean Reinstall after failure or reboots

The kubernetes-docker-multi-node and Swarm clusters are set up for performance evaluation. To prevent comparing apples to oranges we have only set up the core version without any production-grade support such as dns services and continuous deployment. 

An unfortunate consequence is that a cluster node does not always restart correctly after failures or VM reboots.
In that case you'll need stop the docker daemon, unmount existing devices and volumes in /var/lib/docker and reinstall the master or worker nodes by means of a clean install.  The list of commands below typically do the job.

```
sudo service docker stop
sudo su
umount `cat /proc/mounts`
cd /var/lib
rm -r kubelet
rm -r docker
umount docker/aufs/mnt/*
rm -r docker
sudo reboot
...waiting for reboot....
sudo su
cd /var/lib
umount docker/aufs
rm -r docker
cd /home/ubuntu/containers_on_openstack
./dockerinstall
```

We have included these actions in the install scripts of the Docker Swarm and Kubernetes. 
First execute the corresponding `xxxx_pre_reboot.sh` script for cleaning up the old installation. This executes some clean-up actions and reboots the openstack instance. Then after login,  execute the normal install scripts for kubernetes and swarm. Remember the install scripts for kubernetes must be executed as root.


Note that **the juju provided cluster** (https://github.com/eddytruyen/containers_on_openstack/wiki/Deploying-a-highly-available-kubernetes-cluster-via-juju) is a highly available setup of kubernetes which is designed from the ground up to better support multi-node kubernetes deployments in real distributed systems where nodes come and go.
The juju provided Kubernetes cluster thus already manages failures of nodes and planned VM reboots. 


### Troubleshooting Kubernetes

See https://github.com/eddytruyen/containers_on_openstack/wiki/Deploying-a-kubernetes-cluster-with-one-master-and-multiple-workers#issues

### Troubleshooting Docker Swarm

The Docker Swarm scheduler often replies that it cannot find a matching node for a certain container even if there are only a few containers deployed with no explicit resource limits or requests.
Also it is more difficult to enforce that a certain mongodb container is deployed on a specfic node because of the complexity of the filter  mechanism (there are too many filters and filters probably are not completely orthogonal to each other)

For example, the replication set instances should be deployed on docker-worker-1 to -3 because they have flavor `c2m2`
`
When you first run the single mongodb container, the scheduler will report that it cannot deploy the third container of the replication set. 

```
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 run -p 27017:27017 --cpu-shares=2 --name mongo-worker-3 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
docker: Error response from daemon: no resources available to schedule container.
```

To resolve this, you have to stop the single mongodb container. 

```
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                           NAMES
5fbc3c4067bc        mongo:3.2.4         "/entrypoint.sh --rep"   57 seconds ago       Up 56 seconds       172.17.13.51:27017->27017/tcp   docker-worker-3/mongo-worker-2
ae6a895d9bd5        mongo:3.2.4         "/entrypoint.sh --rep"   About a minute ago   Up About a minute   172.17.13.49:27017->27017/tcp   docker-worker-1/mongo-worker-1
292a7aeaba63        mongo:3.2.4         "/entrypoint.sh --log"   3 minutes ago        Up 3 minutes        172.17.13.50:27017->27017/tcp   docker-worker-2/some-mongo
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 stop 292a7aeaba63
292a7aeaba63
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 rm 292a7aeaba63
292a7aeaba63
```

Then run the third container. 

```
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 run -p 27017:27017 --cpu-shares=2 --name mongo-worker-3 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
7de438a24010e86c92d6ab72d523f324340d3ba6b3cd351fac01e4cdc1592761

ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                           NAMES
7de438a24010        mongo:3.2.4         "/entrypoint.sh --rep"   10 seconds ago      Up 9 seconds        172.17.13.50:27017->27017/tcp   docker-worker-2/mongo-worker-3
5fbc3c4067bc        mongo:3.2.4         "/entrypoint.sh --rep"   2 minutes ago       Up 2 minutes        172.17.13.51:27017->27017/tcp   docker-worker-3/mongo-worker-2
ae6a895d9bd5        mongo:3.2.4         "/entrypoint.sh --rep"   2 minutes ago       Up 2 minutes        172.17.13.49:27017->27017/tcp   docker-worker-1/mongo-worker-1
```

Finally run again the single mongodb container.

```
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 run -p 27017:27017  --name some-mongo -v /data/db:/data/db -d mongo:3.2.4  --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
91776fc474e74802e5da7d8ff849d749d641bca76b784c2fdf17d540ead95917
ubuntu@docker-master:~$ docker -H ${MASTER_IP}:4000 ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                           NAMES
91776fc474e7        mongo:3.2.4         "/entrypoint.sh --log"   6 seconds ago        Up 5 seconds        172.17.13.54:27017->27017/tcp   docker-worker-4/some-mongo
7de438a24010        mongo:3.2.4         "/entrypoint.sh --rep"   About a minute ago   Up About a minute   172.17.13.50:27017->27017/tcp   docker-worker-2/mongo-worker-3
5fbc3c4067bc        mongo:3.2.4         "/entrypoint.sh --rep"   3 minutes ago        Up 3 minutes        172.17.13.51:27017->27017/tcp   docker-worker-3/mongo-worker-2
ae6a895d9bd5        mongo:3.2.4         "/entrypoint.sh --rep"   3 minutes ago        Up 3 minutes        172.17.13.49:27017->27017/tcp   docker-worker-1/mongo-worker-1
```


