## General

1) Cassandra docker uses openjdk vm while cassandra recommends installing oracle jvm.
This is not a problem when only running cassandra. Only when developing and building cassandra, the Oracle jdk is needed

## Cassandra directly installed on Ubuntu VM

1) Connection refused

In cassandra.yaml you need to set the rpc address to 0.0.0.0

2)  Resource errors reported: cassandra runs in degraded mode

Most helpful links: 
http://docs.datastax.com/en/cassandra/2.0/cassandra/troubleshooting/trblshootInsufficientResources_r.html

http://stackoverflow.com/questions/9361816/maximum-number-of-processes-in-linux


First I changed `/etc/security/limits.d/cassandra` as follows
```
cassandra        -       memlock         unlimited
cassandra        -       nofile          100000
cassandra        -       as              unlimited
cassandra        -       nproc           32768
root             -       memlock         unlimited
root             -       nofile          100000
root             -       as              unlimited
root             -       nproc           32768
```

I also added a line to /etc/sysctl.conf: `vm.max_map_count = 131072`



Finally 
I added to `/etc/pam.d/common-session`
```
session required        pam_limits.so
```

Now when i restart the cassandra service the requested limits are applied.

However these limits are not applied to the service after a reboot. This is because during a boot the initscript for cassandra is executed and then the limits set by the linux kernel in fork.c apply. Generally the number of processes is computed in the source as `total ram/128`. It is defined in the source as `RLIMIT_PROC`.

So one way to solve this problem is to run cassandra on a server with enough ram. 

I than came across this posts: https://coderwall.com/p/myodcq/setting-max-file-descriptors-and-other-limits-with-upstart-on-debian-ubuntu

3) Installing same open jdk version as Cassandra docker

```
ubuntu@cassandra-4:~$ dpkg --get-selections | grep -v deinstall | grep openjdk
openjdk-7-jre-headless:amd64                    install
ubuntu@cassandra-4:~$ apt-cache showpkg openjdk-7-jre-headless:amd64
#jvm version of cassandra docker not listed in output
ubuntu@cassandra-4:~$ wget http://launchpadlibrarian.net/220694273/openjdk-7-jre-headless_7u85-2.6.1-5_amd64.deb
ubuntu@cassandra-4:~$ sudo dpkg -i openjdk-7-jre-headless_7u85-2.6.1-5_amd64.deb
```
4) Errors during YCSB benchmark run
Worker node1:
```
ERROR [ScheduledTasks:1] 2017-09-28 00:14:54,062 MessagingService.java (line 912
) MUTATION messages were dropped in last 5000 ms: 5337 for internal timeout and
0 for cross node timeout
```
## Cassandra docker

1) There was a reoccurring warning that the JVM could not lock enough memory:

`WARN 09:32:14 Unable to lock JVM memory (ENOMEM). This can result in part of e JVM being swapped out, especially with mmapped I/O enabled. Increase RLIMIT_MLOCK or run Cassandra as root.`

The way to resolve this is to add the memorylock limit in the Upstart configuration of docker. Upstart is the system software used in Debian to start services automatically during bootstrap.

So: add the following lines to /etc/init/docker.conf

```
limit memlock unlimited unlimited
```


2) Apparently the official Cassandra docker image uses OpenJDK instead of Oracle JDK.  You can create your own Oracle JDK docker image by modifying a running Cassandra docker container as follows:

```
apt-get remove openjdk-8-jre-headless:amd64 -y 
apt-get update
apt-get install wget -y
wget https://blog.anantshri.info/content/uploads/2010/09/add-apt-repository.sh.txt
mv add-apt-repository.sh.txt add-apt-repository.sh
chmod 755 add-apt-repository.sh
./add-apt-repository.sh ppa:webupd8team/java
apt-get install oracle-java8-set-default
apt-get update
apt-get install cassandra -y
```
However, as noted above, Openjdk is fine when running cassandra. As such I preferred to use the official cassandra container image.

## Kubernetes
I use the following project: 
https://github.com/IBM/Scalable-Cassandra-deployment-on-Kubernetes => Replication Controller

### Building the Dockerfile
To build the Dockerfile under [images/controller-image](https://github.com/IBM/Scalable-Cassandra-deployment-on-Kubernetes/tree/master/images/controller-image) directory ensure that all files in the images directory have chmod +x permissions and to be sure I also changed owner and group of these files to root. Otherwise, the docker container fails to start with the error: Permission denied. 

### Using Service IPs instead of DNSNames/PodIPs with HeadlessServices in Kubernetes

When using separate RC for each node, there is a problem when bootstrapping Cassandra in Docker containers. Cassandra is designed in such a way that when it starts it tries to immediately connect with the ServiceIP. However a general problem with Docker containers is that the command that is executed when starting a cassandra container cannot connect to the container via its ServiceIP. However when that command does not perform such connection attempts and finishes executing successfully , the container is then able to reach itself via its ServiceIp address. 

Specifically for Cassandra, you solve this problem by turning auto bootstrapping of cassandra nodes off. You do that by setting `auto_bootstrap` to `false` in `/etc/cassandra/cassandra.yaml`. The simplest way is to add the following command to the Dockerfile or custom-entrypoint.sh in folder [images/controller-image](https://github.com/IBM/Scalable-Cassandra-deployment-on-Kubernetes/tree/master/images/controller-image):

```
echo "auto_bootstrap: false" >> /etc/cassandra/cassandra.yaml
```

According to the Cassandra documentation, you must then manually start the cassandra instances by executing
`docker exec -it <container id> nodetool rebuild`. But that doesn't change anything. What does work, is rebooting the VMs on which cassandra nodes are running


### Exposing cassandra clusters to external clients

Exposing the endpoints of cassandra database cluster instances to clients outside the swarm cluster has not succeeded until now. These endpoints need to be configured with private or public IP addresses of the VM in order for the external client to reach them. Cassandra is however designed in such a way that when it starts it tries to immediately connect with the  host IP address  (set as `CASSANDRA_LISTEN_ADDRESS` environment variable -- see below and therefore fails.  On the other hand, Mongodb replicasets  nodes are first all started  in a clean state, and then a separate initating command is executed such that the primary and secondary nodes can form a replicaset.

Below you see a detailed account of this observation for cassandra (I create these with docker swarm but the same problem appears in `docker run -d`  (in NAT mode, thus without --net=host option)

1) On the one hand, a container created  by 

```
docker service create  --name cassandra-service
--publish mode=host,target=7000,published=7000,protocol=tcp 
-e CASSANDRA_SEEDS=host IP address  -e CASSANDRA_LISTEN_ADDRESS=host IP address
```
fails with the message that it cannot connect to the listen address: `<host IP address>:7000`

2) On the other hand, a container attached to an overlay network, created by
```
docker service create  --network cassandra-net --name cassandra-service
-e CASSANDRA_SEEDS=cassandra-service  -e CASSANDRA_BROADCAST_ADDRESS=cassandra-service
```
starts correctly and at the same time I can connect to the host ip address on any port that is exposed in the Dockerfile of the cassandra:2.0 image:

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                                         NAMES
07603a75a379        cassandra:2.0       "/docker-entrypoin..."   About a minute ago   Up About a minute   7000-7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp   cassandra-service-1.1.m243u97zku15w08m6puytdngs

$ docker exec -it 1e61ec16f8d0 bash
root@1e61ec16f8d0:/# cqlsh 172.17.13.151
Connected to Test Cluster at 172.17.13.151:9160.
[cqlsh 4.1.1 | Cassandra 2.0.17 | CQL spec 3.1.1 | Thrift protocol 19.39.0]
```
Similarly, the same can be observed during the creation of a second cassandra node

1) If I create a second cassandra container on another node by

```
docker service create  --network cassandra-net --name cassandra-service-2
-e CASSANDRA_SEEDS=cassandra-service  -e CASSANDRA_BROADCAST_ADDRESS=cassandra-service-2
```
the container fails with the runtime exception that it cannot gossip with the  seed:

```
java.lang.RuntimeException: Unable to gossip with any seeds
        at org.apache.cassandra.gms.Gossiper.doShadowRound(Gossiper.java:1322)
        at org.apache.cassandra.service.StorageService.checkForEndpointCollision(StorageService.java:457)
```
2) On the other hand, if I create a cassandra container via `docker run -d`,  I can reach the seed node via its host IP address:

```
$ docker run -d cassandra:2.0
d87a79cc3de8cd7e4cf40284d1eca91ceb660581cc71082fe64a6b84a09fbd77
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                         NAMES
d87a79cc3de8        cassandra:2.0       "/docker-entrypoin..."   3 seconds ago       Up 2 seconds        7000-7001/tcp, 7199/tcp, 9042/tcp, 9160/tcp   trusting_ardinghelli
$ docker exec -it d87a79cc3de8 bash
root@d87a79cc3de8:/# cqlsh 172.17.13.151
Connected to Test Cluster at 172.17.13.151:9160.
[cqlsh 4.1.1 | Cassandra 2.0.17 | CQL spec 3.1.1 | Thrift protocol 19.39.0]
Use HELP for help.
cqlsh>
```
Summary: 
Our conclusion in general is that the command that is executed when starting docker containers  cannot connect to the container via its host IP address. However when that command does not perform such connection attempts and finishes executing successfully , the container is then able to reach itself via its host IP address.  

Specifically for Cassandra, you solve this problem by turning auto bootstrapping of cassandra nodes off. You do that by setting `auto_bootstrap` to `false` in `/etc/cassandra/cassandra.yaml` using an entrypoint command in Compose V3:

```
version: '3'
services:
  cassandra-1:
    image: cassandra:2.0
    entrypoint:
    - "sh"
    - "-c"
    - "echo auto_bootstrap: false >> /etc/cassandra/cassandra.yaml; /docker-entrypoint.sh cassandra -f"
    environment:
      CASSANDRA_BROADCAST_ADDRESS: 172.17.13.151
    volumes:
    - volume1:/var/lib/cassandra
    ports:
    - "7000:7000"
    - "7001"
    - "7199"
    - "9042:9042"
    - "9160:9160"
```

and then manually start cassandra nodes by executing `docker exec -it <container id> nodetool rebuild`.

### Rules for using datastax client
https://www.datastax.com/dev/blog/4-simple-rules-when-using-the-datastax-drivers-for-cassandra