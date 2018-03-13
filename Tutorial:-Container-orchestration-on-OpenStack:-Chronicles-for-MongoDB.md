# Overview of our test setup

We have four mongodb replication sets deployed, each of which are running as different kind of clusters: A kubernetes cluster, a docker swarm cluster, a replication set based on separate mongodb containers and as the baseline a natively deployed mongo replication set. 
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

Suppose, we want to set up a Kubernetes cluster with one master instance and 4 worker instances. Worker instances run on differrent physical machines, called droplets, of the underlying openstack cloud (see above section).  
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

Suppose we want to setup a Docker Swarm* cluster with one master instance and 4 worker instances. To achieve the most fair comparison with the Kubernetes cluster, these instances are configured in exactly the same manner as the kubernetes cluster.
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



# Deployment of a mongo replication set 

We install a replication set on three worker nodes with a `c2m2` flavor 

#### Native deployment
For the native mongodb replication setup, instructions are provided here: https://github.com/eddytruyen/containers_on_openstack/wiki/Installing-MongoDB-replicasets-directly-in-Ubuntu-VM

Deploy these three mongodb process on `mongodb-1`, `mongodb-3` and `mongodb-3` 



#### Deployment in Kubernetes via HostPorts
The replication set will be deployed on instances `kube-worker-1`, 
`kube-worker-2`and `kube-worker-3`. 

To do this, execute the following commands on instance `kube-master`:

```
cd containers_on_openstack/kube-yaml-files-of-services/kube-mongo/experiment-2/replicaset
for i in `seq 1 3`; do kubectl label node kube-worker-$i mongodbHost-$i="true"; done
for i in `seq 1 3`; do kubectl create -f mongo-service-$i.yaml; kubectl create -f mongo-controller-$i.yaml; done
```

Before executing the above for loop, check first if the mongo-controller files have opened a HostPort on 27017

Execute in each container a bash script that adds mongodb-1, mongodb-2, mongodb-3 entries to /etc/hosts with the respective IP addresses of kube-worker-1, kube-worker-2. kube-worker-3 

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

Copy And paste the content from following rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "mongodb-1",
...                "priority" : 10,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "mongodb-2",
...                "priority" : 9,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "mongodb-3",
...                "priority" : 8,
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


#### Deployment in Swarm 

Create local volumes on each worker node
```
for i in `seq 3`; do ssh -A ubuntu@swarm-worker-$i \
'cd containers_on_openstack/kube-yaml-files-of-services/kube-mongo/experiment-2/swarm \
./create_local_volume $i'; done
```

On master node:
```
cd containers_on_openstack/kube-yaml-files-of-services/kube-mongo/experiment-2/swarm
./create_network.sh
./create_mongo_node-port_services.sh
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
docker run --net=host -p 27017:27017 --name mongo-worker-1 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```

Open the file `containers_on_openstack/kube-yaml-files-of-services/mongo/replicaset/rs-initiate-command-Containerport` and modify the host fields to the IP addresses of `docker-mongodb-1`, `docker-mongodb-2` and `docker-mongodb-3`

Then open a mongo shell to one one of the instances 

```
docker execute -it <containerid> bash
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

This was done using dstat

```
sudo apt-get install dstat
containers_on_openstack/dstat_start.sh <name of experiment>

```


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


#### Running a mongo-workload
```
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb
```
