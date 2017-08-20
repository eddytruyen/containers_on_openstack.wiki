I installed mongodb version 3.2.4 on Ubuntu trusty 14.04 using the official Mongodb documentation

I created a mongo service based on a mongodb 3.2.4 Pod in kubernetes. See: https://github.com/eddytruyen/kubernetes_on_openstack#mongo

Specific configuration options of baseline version:

```
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.201
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:02:04 UTC 2016

  System load:  0.0               Processes:           70
  Usage of /:   2.9% of 49.18GB   Users logged in:     0
  Memory usage: 12%               IP address for eth0: 172.17.13.201
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Tue Apr 12 15:02:04 2016 from 172.16.0.8
ubuntu@mongod:~$ more /etc/mongod.conf
# mongod.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0


#processManagement:

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:
ubuntu@mongod:~$
```

The same configuration is used by the mongodb docker container instance:

```
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.187
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:18:49 UTC 2016

  System load:  0.0               Processes:             72
  Usage of /:   3.3% of 49.18GB   Users logged in:       0
  Memory usage: 11%               IP address for eth0:   172.17.13.187
  Swap usage:   0%                IP address for lxcbr0: 10.0.3.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

131 packages can be updated.
65 updates are security updates.


Last login: Tue Apr 12 15:18:49 2016 from 172.16.0.8
ubuntu@juju-deployer:~$ ssh ubuntu@172.17.13.198
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-83-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:18:55 UTC 2016

  System load:  1.43               Processes:           85
  Usage of /:   11.8% of 49.18GB   Users logged in:     0
  Memory usage: 8%                 IP address for eth0: 172.17.13.198
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

16 packages can be updated.
11 updates are security updates.


Last login: Tue Apr 12 15:18:57 2016 from host-172-17-13-187.openstacklocal
ubuntu@juju-openstack-machine-6:~$ kubectl get pods -l name=mongo
NAME                     READY     STATUS    RESTARTS   AGE
mongo-controller-lby9k   1/1       Running   1          30m
ubuntu@juju-openstack-machine-6:~$ kubectl describe pods -l name=mongo | grep Node
Node:                           172.17.13.198/172.17.13.198
  29m           29m             4       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
  30m           29m             7       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
  17m           16m             7       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
ubuntu@juju-openstack-machine-6:~$ kubectl describe pods -l name=mongo | grep Node:
Node:                           172.17.13.198/172.17.13.198
ubuntu@juju-openstack-machine-6:~$
ubuntu@juju-openstack-machine-6:~$ docker ps | grep mongo
µ14cf3328138b        mongo                                       "/entrypoint.sh mongo"   5 minutes ago       Up 5 minutes                                   k8s_mongo.a52a19e0_mongo-controller-lby9k_default_6a1b3519-00be-11e6-bd70-fa163e1bb692_7644f047
1c8252040981        gcr.io/google_containers/pause:0.8.0        "/pause"                 6 minutes ago       Up 5 minutes        0.0.0.0:27017->27017/tcp   k8s_POD.9de0045b_mongo-controller-lby9k_default_6a1b3519-00be-11e6-bd70-fa163e1bb692_aaa6504d
ubuntu@juju-openstack-machine-6:~$ docker exec -it µ14cf3328138b bash
Error response from daemon: No such container: µ14cf3328138b
ubuntu@juju-openstack-machine-6:~$ docker exec -it 14cf3328138b bash
root@mongo-controller-lby9k:/# more /etc/mongod.conf.orig
# mongod.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1


#processManagement:

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:
root@mongo-controller-lby9k:/#
```
I noticed three diffences:

1. kubernetes instance runs on ubuntu 14.04.4 while native mongodb runs on 14.04.3. Solution: Perform `sudo apt-get update` and `sudo apt-get dist-upgrade`. Also reboot the instance when this is requested after login

2. There are more processes running on the machine with the kubernetes instance. This is normal because kubernetes is not running on the machine with the native mongodb instance

3. The official mongodb docker image was not based on the ubuntu:14.04.4 base but on debian:weizy. After experiments with a mongod docker image based on ubuntu:14:04.4, it seems that the performance of the official mongo docker image the most optimized, so we continued the experiments with the official mongod docker image.
 
## Installing resource consumption metrics suite at the machines

This was done using sysstat package:

```
sudo apt-get install sysstat
```
How to configure this package can be found here: http://www.leonardoborda.com/blog/how-to-configure-sysstatsar-on-ubuntudebian/

Automated scripts for installing and configuring sysstat are available in the code repository.
First execute `./install_sysstat`, then execute `sudo su`, then execute `./configure_sysstat`. To start or stop sysstat
execute `./start_sysstat` and `./stop_sysstat`. respectively. 
 


Use `sar -r ` and `sar` for memory and cpu utilisation views

## Installing and running the YCSB benchmark

```
git clone https://github.com/brianfrankcooper/YCSB.git
sudo apt-get install default-jre default-jdk
sudo apt-get install maven
cd YCSB
mvn clean install
# Kubernetes
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb

# Mongo native
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.159:27017/ycsb
```
Thus simple test inserts 100K records on both instances  beide instances. Before running the tests, you have to make sure that you wipe the databases, otherwise you will have errors.
```
1) mongo -host 192.168.104.109:31745
2) show dbs
3) use ycsb
4) db.dropDatabase()
5) exit
``` 

The performance results were showing a surprisingly high performance overhead for the Kubernetes cluster

### Kubernetes

```
1str run via floating IP
[OVERALL], RunTime(ms), 138091.0
[OVERALL], Throughput(ops/sec), 724.1601552599373
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3855.0
[CLEANUP], MinLatency(us), 3854.0
[CLEANUP], MaxLatency(us), 3855.0
[CLEANUP], 95thPercentileLatency(us), 3855.0
[CLEANUP], 99thPercentileLatency(us), 3855.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1373.41302
[INSERT], MinLatency(us), 645.0
[INSERT], MaxLatency(us), 680447.0
[INSERT], 95thPercentileLatency(us), 2115.0
[INSERT], 99thPercentileLatency(us), 11431.0
[INSERT], Return=OK, 100000

2nd run via dnetcloud IP:

[OVERALL], RunTime(ms), 86749.0
[OVERALL], Throughput(ops/sec), 1152.751040357814
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3077.0
[CLEANUP], MinLatency(us), 3076.0
[CLEANUP], MaxLatency(us), 3077.0
[CLEANUP], 95thPercentileLatency(us), 3077.0
[CLEANUP], 99thPercentileLatency(us), 3077.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 860.15053
[INSERT], MinLatency(us), 489.0
[INSERT], MaxLatency(us), 350463.0
[INSERT], 95thPercentileLatency(us), 1422.0
[INSERT], 99thPercentileLatency(us), 3755.0
[INSERT], Return=OK, 100000

3rd run via dnetcloudIP

[OVERALL], RunTime(ms), 81820.0
[OVERALL], Throughput(ops/sec), 1222.195062331948
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4710.0
[CLEANUP], MinLatency(us), 4708.0
[CLEANUP], MaxLatency(us), 4711.0
[CLEANUP], 95thPercentileLatency(us), 4711.0
[CLEANUP], 99thPercentileLatency(us), 4711.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 810.78707
[INSERT], MinLatency(us), 487.0
[INSERT], MaxLatency(us), 111935.0
[INSERT], 95thPercentileLatency(us), 1419.0
[INSERT], 99thPercentileLatency(us), 2573.0
[INSERT], Return=OK, 100000

4rd run

[OVERALL], RunTime(ms), 89276.0
[OVERALL], Throughput(ops/sec), 1120.1218692593754
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3781.0
[CLEANUP], MinLatency(us), 3780.0
[CLEANUP], MaxLatency(us), 3781.0
[CLEANUP], 95thPercentileLatency(us), 3781.0
[CLEANUP], 99thPercentileLatency(us), 3781.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 884.95491
[INSERT], MinLatency(us), 484.0
[INSERT], MaxLatency(us), 204799.0
[INSERT], 95thPercentileLatency(us), 1534.0
[INSERT], 99thPercentileLatency(us), 3507.0
[INSERT], Return=OK, 100000

5ft run
[OVERALL], RunTime(ms), 108862.0
[OVERALL], Throughput(ops/sec), 918.5941834616303
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 5158.0
[CLEANUP], MinLatency(us), 5156.0
[CLEANUP], MaxLatency(us), 5159.0
[CLEANUP], 95thPercentileLatency(us), 5159.0
[CLEANUP], 99thPercentileLatency(us), 5159.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1080.4988
[INSERT], MinLatency(us), 483.0
[INSERT], MaxLatency(us), 550399.0
[INSERT], 95thPercentileLatency(us), 1795.0
[INSERT], 99thPercentileLatency(us), 5539.0
[INSERT], Return=OK, 100000

CPU utilisation

                CPU     %user     %nice   %system   %iowait    %steal     %idle

03:14:01 PM     all      5.56      0.02      4.10      0.07      0.00     90.26
03:15:01 PM     all      6.48      0.02      4.47      0.13      0.00     88.90
03:16:01 PM     all      6.07      0.02      4.05      0.29      0.00     89.58
03:17:02 PM     all      9.74      0.00     13.88      1.82      0.00     74.56
03:18:01 PM     all     17.73      0.02     52.15      6.08      0.00     24.02
03:19:01 PM     all     21.96      0.07     36.66      5.99      0.00     35.31
03:20:01 PM     all      6.42      0.02      6.40      1.11      0.00     86.05
03:21:01 PM     all      6.08      0.03      3.66      0.20      0.00     90.03
```

### Mongo Native:

```
1st run via floating IP

[OVERALL], RunTime(ms), 67641.0
[OVERALL], Throughput(ops/sec), 1478.3932821809258
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3179.0
[CLEANUP], MinLatency(us), 3178.0
[CLEANUP], MaxLatency(us), 3179.0
[CLEANUP], 95thPercentileLatency(us), 3179.0
[CLEANUP], 99thPercentileLatency(us), 3179.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 668.92699
[INSERT], MinLatency(us), 437.0
[INSERT], MaxLatency(us), 833023.0
[INSERT], 95thPercentileLatency(us), 877.0
[INSERT], 99thPercentileLatency(us), 1171.0
[INSERT], Return=OK, 100000

2nd run via dnetcloud  IP

[OVERALL], RunTime(ms), 23398.0
[OVERALL], Throughput(ops/sec), 4273.869561500983
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3077.0
[CLEANUP], MinLatency(us), 3076.0
[CLEANUP], MaxLatency(us), 3077.0
[CLEANUP], 95thPercentileLatency(us), 3077.0
[CLEANUP], 99thPercentileLatency(us), 3077.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 227.39933
[INSERT], MinLatency(us), 142.0
[INSERT], MaxLatency(us), 97535.0
[INSERT], 95thPercentileLatency(us), 457.0
[INSERT], 99thPercentileLatency(us), 726.0
[INSERT], Return=OK, 100000

3rd run:

[OVERALL], RunTime(ms), 23482.0
[OVERALL], Throughput(ops/sec), 4258.581040797207
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3247.0
[CLEANUP], MinLatency(us), 3246.0
[CLEANUP], MaxLatency(us), 3247.0
[CLEANUP], 95thPercentileLatency(us), 3247.0
[CLEANUP], 99thPercentileLatency(us), 3247.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 228.66076
[INSERT], MinLatency(us), 141.0
[INSERT], MaxLatency(us), 222207.0
[INSERT], 95thPercentileLatency(us), 449.0
[INSERT], 99thPercentileLatency(us), 733.0
[INSERT], Return=OK, 100000

4rd run via dnetcloud IP

[OVERALL], RunTime(ms), 75378.0
[OVERALL], Throughput(ops/sec), 1326.6470322905889
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 5098.0
[CLEANUP], MinLatency(us), 5096.0
[CLEANUP], MaxLatency(us), 5099.0
[CLEANUP], 95thPercentileLatency(us), 5099.0
[CLEANUP], 99thPercentileLatency(us), 5099.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 746.85722
[INSERT], MinLatency(us), 143.0
[INSERT], MaxLatency(us), 1131519.0
[INSERT], 95thPercentileLatency(us), 748.0
[INSERT], 99thPercentileLatency(us), 9999.0
[INSERT], Return=OK, 100000

5th run

[OVERALL], RunTime(ms), 25159.0
[OVERALL], Throughput(ops/sec), 3974.7207758654954
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 8484.0
[CLEANUP], MinLatency(us), 8480.0
[CLEANUP], MaxLatency(us), 8487.0
[CLEANUP], 95thPercentileLatency(us), 8487.0
[CLEANUP], 99thPercentileLatency(us), 8487.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 244.58484
[INSERT], MinLatency(us), 137.0
[INSERT], MaxLatency(us), 505087.0
[INSERT], 95thPercentileLatency(us), 451.0
[INSERT], 99thPercentileLatency(us), 779.0
[INSERT], Return=OK, 100000


03:24:01 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
03:20:01 PM     all      0.52      0.00      0.58      0.13      0.00     98.77
03:21:01 PM     all      0.53      0.00      0.50      0.08      0.00     98.88
03:22:01 PM     all      7.22      0.00      4.73      8.52      0.00     79.53
03:23:01 PM     all      6.91      0.00     13.55      7.36      0.00     72.18
03:24:01 PM     all      0.50      0.00      0.84      0.18      0.00     98.48
```

# Evaluating Docker without and with Kubernetes

To determine whether the overhead really comes from Kubernetes I ran the same test with only a docker container instance

I created the mongod docker instance using the following command

```
sudo docker run -p 27017:27017 --name some-mongo -v /my/own/datadir:/data/db -d mongo:3.2.4 --storageEngine wiredTiger
```

The results of the test on ubuntu 14:04.4 machines are shown below. We can conclude that the largest part of the overhead comes from the docker container and not from kubernetes. The additional overhead of Kubernetes on runtime is 12% and latency is 14% when compared with a mongodb docker instance running on a machine with an idle kubernetes master process. 

### Machine with only docker installed and no kubernetes

**Experiment number 1**

1st run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 69753.0
[OVERALL], Throughput(ops/sec), 1433.6300947629493
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4942.0
[CLEANUP], MinLatency(us), 4940.0
[CLEANUP], MaxLatency(us), 4943.0
[CLEANUP], 95thPercentileLatency(us), 4943.0
[CLEANUP], 99thPercentileLatency(us), 4943.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 690.11952
[INSERT], MinLatency(us), 389.0
[INSERT], MaxLatency(us), 203007.0
[INSERT], 95thPercentileLatency(us), 1094.0
[INSERT], 99thPercentileLatency(us), 2099.0
[INSERT], Return=OK, 100000
```
2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 77255.0
[OVERALL], Throughput(ops/sec), 1294.4146009966992
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3405.0
[CLEANUP], MinLatency(us), 3404.0
[CLEANUP], MaxLatency(us), 3405.0
[CLEANUP], 95thPercentileLatency(us), 3405.0
[CLEANUP], 99thPercentileLatency(us), 3405.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 765.04559
[INSERT], MinLatency(us), 376.0
[INSERT], MaxLatency(us), 202623.0
[INSERT], 95thPercentileLatency(us), 1155.0
[INSERT], 99thPercentileLatency(us), 2339.0
[INSERT], Return=OK, 100000
```

3rd run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 67639.0
[OVERALL], Throughput(ops/sec), 1478.436996407398
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3287.0
[CLEANUP], MinLatency(us), 3286.0
[CLEANUP], MaxLatency(us), 3287.0
[CLEANUP], 95thPercentileLatency(us), 3287.0
[CLEANUP], 99thPercentileLatency(us), 3287.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 668.64482
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 202751.0
[INSERT], 95thPercentileLatency(us), 1081.0
[INSERT], 99thPercentileLatency(us), 2016.0
[INSERT], Return=OK, 100000
```

4rd run 
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 89936.0
[OVERALL], Throughput(ops/sec), 1111.9017968333037
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4410.0
[CLEANUP], MinLatency(us), 4408.0
[CLEANUP], MaxLatency(us), 4411.0
[CLEANUP], 95thPercentileLatency(us), 4411.0
[CLEANUP], 99thPercentileLatency(us), 4411.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 892.283
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 471039.0
[INSERT], 95thPercentileLatency(us), 1206.0
[INSERT], 99thPercentileLatency(us), 5775.0
[INSERT], Return=OK, 100000
```
**Experiment number 2**

5th run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 77236.0
[OVERALL], Throughput(ops/sec), 1294.7330260500285
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 6558.0
[CLEANUP], MinLatency(us), 6556.0
[CLEANUP], MaxLatency(us), 6559.0
[CLEANUP], 95thPercentileLatency(us), 6559.0
[CLEANUP], 99thPercentileLatency(us), 6559.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 764.9302
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 408831.0
[INSERT], 95thPercentileLatency(us), 1152.0
[INSERT], 99thPercentileLatency(us), 2265.0
[INSERT], Return=OK, 100000
```

6th run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 73354.0
[OVERALL], Throughput(ops/sec), 1363.2521743872182
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3957.0
[CLEANUP], MinLatency(us), 3956.0
[CLEANUP], MaxLatency(us), 3957.0
[CLEANUP], 95thPercentileLatency(us), 3957.0
[CLEANUP], 99thPercentileLatency(us), 3957.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 726.77226
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 101567.0
[INSERT], 95thPercentileLatency(us), 1147.0
[INSERT], 99thPercentileLatency(us), 2193.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$
```

### Machine with docker-engine and idle kubernetes cluster installed 

**Experiment number 2**

1st run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:27018/ycsb
[OVERALL], RunTime(ms), 77172.0
[OVERALL], Throughput(ops/sec), 1295.8067692945629
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3237.0
[CLEANUP], MinLatency(us), 3236.0
[CLEANUP], MaxLatency(us), 3237.0
[CLEANUP], 95thPercentileLatency(us), 3237.0
[CLEANUP], 99thPercentileLatency(us), 3237.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 764.3117
[INSERT], MinLatency(us), 377.0
[INSERT], MaxLatency(us), 89983.0
[INSERT], 95thPercentileLatency(us), 1294.0
[INSERT], 99thPercentileLatency(us), 3387.0
[INSERT], Return=OK, 100000
```
2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:27018/ycsb
[OVERALL], RunTime(ms), 76892.0
[OVERALL], Throughput(ops/sec), 1300.5254122665556
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3289.0
[CLEANUP], MinLatency(us), 3288.0
[CLEANUP], MaxLatency(us), 3289.0
[CLEANUP], 95thPercentileLatency(us), 3289.0
[CLEANUP], 99thPercentileLatency(us), 3289.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 762.1037
[INSERT], MinLatency(us), 382.0
[INSERT], MaxLatency(us), 94143.0
[INSERT], 95thPercentileLatency(us), 1309.0
[INSERT], 99thPercentileLatency(us), 3297.0
[INSERT], Return=OK, 100000
```


### Machine with mongod deployed as pod on Kubernetes

**Experiment number 1**

Data from experiment 1 deviated more than 60 procent from previous measurements of mongodb pods (see top of this page). 
So there was something wrong with the kubernetes setup. 

Experiment 1 aboorted

**Experiment number 2**

```
[OVERALL], RunTime(ms), 85665.0
[OVERALL], Throughput(ops/sec), 1167.3378859510885
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3743.0
[CLEANUP], MinLatency(us), 3742.0
[CLEANUP], MaxLatency(us), 3743.0
[CLEANUP], 95thPercentileLatency(us), 3743.0
[CLEANUP], 99thPercentileLatency(us), 3743.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 849.45982
[INSERT], MinLatency(us), 480.0
[INSERT], MaxLatency(us), 226559.0
[INSERT], 95thPercentileLatency(us), 1478.0
[INSERT], 99thPercentileLatency(us), 3305.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 86551.0
[OVERALL], Throughput(ops/sec), 1155.3881526498828
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4430.0
[CLEANUP], MinLatency(us), 4428.0
[CLEANUP], MaxLatency(us), 4431.0
[CLEANUP], 95thPercentileLatency(us), 4431.0
[CLEANUP], 99thPercentileLatency(us), 4431.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 858.08913
[INSERT], MinLatency(us), 484.0
[INSERT], MaxLatency(us), 106239.0
[INSERT], 95thPercentileLatency(us), 1453.0
[INSERT], 99thPercentileLatency(us), 3475.0
[INSERT], Return=OK, 100000
```



### Base line comparison mongodb native

**Experiment number 1**

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 27438.0
[OVERALL], Throughput(ops/sec), 3644.580508783439
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3103.0
[CLEANUP], MinLatency(us), 3102.0
[CLEANUP], MaxLatency(us), 3103.0
[CLEANUP], 95thPercentileLatency(us), 3103.0
[CLEANUP], 99thPercentileLatency(us), 3103.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 267.51313
[INSERT], MinLatency(us), 139.0
[INSERT], MaxLatency(us), 817663.0
[INSERT], 95thPercentileLatency(us), 455.0
[INSERT], 99thPercentileLatency(us), 770.0
[INSERT], Return=OK, 100000
```

**Experiment number 2**

2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 23423.0
[OVERALL], Throughput(ops/sec), 4269.307945182086
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2781.0
[CLEANUP], MinLatency(us), 2780.0
[CLEANUP], MaxLatency(us), 2781.0
[CLEANUP], 95thPercentileLatency(us), 2781.0
[CLEANUP], 99thPercentileLatency(us), 2781.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 227.68798
[INSERT], MinLatency(us), 140.0
[INSERT], MaxLatency(us), 99263.0
[INSERT], 95thPercentileLatency(us), 453.0
[INSERT], 99thPercentileLatency(us), 741.0
[INSERT], Return=OK, 100000
```
3rd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 24439.0
[OVERALL], Throughput(ops/sec), 4091.820450918614
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3221.0
[CLEANUP], MinLatency(us), 3220.0
[CLEANUP], MaxLatency(us), 3221.0
[CLEANUP], 95thPercentileLatency(us), 3221.0
[CLEANUP], 99thPercentileLatency(us), 3221.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 237.59814
[INSERT], MinLatency(us), 141.0
[INSERT], MaxLatency(us), 276735.0
[INSERT], 95thPercentileLatency(us), 461.0
[INSERT], 99thPercentileLatency(us), 757.0
[INSERT], Return=OK, 100000
```

### Running the YSCB benchmark local to Docker and Mongodb

The huge overhead of the docker container cannot be explained based on existing knowlegde of the state-of-the-art.
Therefore we conducted some experiments

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
Loading workload...
Starting test.
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27018], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27018
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27018, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27018
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27018, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=655700}
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27018
Apr 18, 2016 10:12:12 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27018 because the pool has been closed.
[OVERALL], RunTime(ms), 28753.0
[OVERALL], Throughput(ops/sec), 3477.8979584738986
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4049.0
[CLEANUP], MinLatency(us), 4048.0
[CLEANUP], MaxLatency(us), 4049.0
[CLEANUP], 95thPercentileLatency(us), 4049.0
[CLEANUP], 99thPercentileLatency(us), 4049.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 280.52608
[INSERT], MinLatency(us), 149.0
[INSERT], MaxLatency(us), 94335.0
[INSERT], 95thPercentileLatency(us), 472.0
[INSERT], 99thPercentileLatency(us), 761.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ sudo service mongod restart
sudo: unable to resolve host yscb-machine
mongod: unrecognized service
ubuntu@yscb-machine:~/YCSB$ sudo service mongo restart
sudo: unable to resolve host yscb-machine
mongo: unrecognized service
ubuntu@yscb-machine:~/YCSB$ sudo service mongodb restart
sudo: unable to resolve host yscb-machine
mongodb stop/waiting
mongodb start/running, process 13361
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Exception in monitor thread while connecting to server localhost:27017
com.mongodb.MongoSocketOpenException: Exception opening socket
        at com.mongodb.connection.SocketStream.open(SocketStream.java:63)
        at com.mongodb.connection.InternalStreamConnection.open(InternalStreamConnection.java:114)
        at com.mongodb.connection.DefaultServerMonitor$ServerMonitorRunnable.run(DefaultServerMonitor.java:127)
        at java.lang.Thread.run(Thread.java:745)
Caused by: java.net.ConnectException: Connection refused
        at java.net.PlainSocketImpl.socketConnect(Native Method)
        at java.net.AbstractPlainSocketImpl.doConnect(AbstractPlainSocketImpl.java:339)
        at java.net.AbstractPlainSocketImpl.connectToAddress(AbstractPlainSocketImpl.java:200)
        at java.net.AbstractPlainSocketImpl.connect(AbstractPlainSocketImpl.java:182)
        at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:392)
        at java.net.Socket.connect(Socket.java:579)
        at com.mongodb.connection.SocketStreamHelper.initialize(SocketStreamHelper.java:50)
        at com.mongodb.connection.SocketStream.open(SocketStream.java:58)
        ... 3 more

Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING, exception={com.mongodb.MongoSocketOpenException: Exception opening socket}, caused by {java.net.ConnectException: Connection refused}}]}. Waiting for 30000 ms before timing out
Exception while trying bulk insert with 0
com.mongodb.MongoTimeoutException: Timed out after 30000 ms while waiting for a server that matches PrimaryServerSelector. Client view of cluster state is {type=UNKNOWN, servers=[{address=localhost:27017, type=UNKNOWN, state=CONNECTING, exception={com.mongodb.MongoSocketOpenException: Exception opening socket}, caused by {java.net.ConnectException: Connection refused}}]
        at com.mongodb.connection.BaseCluster.createTimeoutException(BaseCluster.java:370)
        at com.mongodb.connection.BaseCluster.selectServer(BaseCluster.java:101)
        at com.mongodb.binding.ClusterBinding$ClusterBindingConnectionSource.<init>(ClusterBinding.java:75)
        at com.mongodb.binding.ClusterBinding$ClusterBindingConnectionSource.<init>(ClusterBinding.java:71)
        at com.mongodb.binding.ClusterBinding.getWriteConnectionSource(ClusterBinding.java:68)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:175)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:208)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:579)
        at com.yahoo.ycsb.ClientThread.run(Client.java:346)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 30229.0
[OVERALL], Throughput(ops/sec), 0.0
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 1056.0
[CLEANUP], MinLatency(us), 1056.0
[CLEANUP], MaxLatency(us), 1056.0
[CLEANUP], 95thPercentileLatency(us), 1056.0
[CLEANUP], 99thPercentileLatency(us), 1056.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 3.002368E7
[INSERT-FAILED], MinLatency(us), 3.0015488E7
[INSERT-FAILED], MaxLatency(us), 3.0031871E7
[INSERT-FAILED], 95thPercentileLatency(us), 3.0031871E7
[INSERT-FAILED], 99thPercentileLatency(us), 3.0031871E7
[INSERT], Operations, 0.0
[INSERT], AverageLatency(us), NaN
[INSERT], MinLatency(us), 9.223372036854776E18
[INSERT], MaxLatency(us), 0.0
[INSERT], 95thPercentileLatency(us), 0.0
[INSERT], 99thPercentileLatency(us), 0.0
[INSERT], Return=ERROR, 1
ubuntu@yscb-machine:~/YCSB$ ^C
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
Mon Apr 18 22:13:47.511 Error: couldn't connect to server 127.0.0.1:27017 at src/mongo/shell/mongo.js:145
exception: connect failed
ubuntu@yscb-machine:~/YCSB$ sudo docker ps
sudo: unable to resolve host yscb-machine
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                      NAMES
f26fd1ea1d85        mongo:3.2.4         "/entrypoint.sh --sto"   3 minutes ago       Up 3 minutes        0.0.0.0:27018->27017/tcp   some-mongo
ubuntu@yscb-machine:~/YCSB$ sudo docker stop f26fd1ea1d85
sudo: unable to resolve host yscb-machine
f26fd1ea1d85
ubuntu@yscb-machine:~/YCSB$ sudo docker rm f26fd1ea1d85
sudo: unable to resolve host yscb-machine
f26fd1ea1d85
ubuntu@yscb-machine:~/YCSB$ ps -aux | grep mongodb
ubuntu   13494  0.0  0.0  10460   940 pts/0    S+   22:15   0:00 grep --color=auto mongodb
ubuntu@yscb-machine:~/YCSB$ ps -aux | grep mongo
ubuntu   13496  0.0  0.0  10460   936 pts/0    R+   22:15   0:00 grep --color=auto mongo
ubuntu@yscb-machine:~/YCSB$ sudo service mongodb restart
sudo: unable to resolve host yscb-machine
stop: Unknown instance:
mongodb start/running, process 13508
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
> show dbs
local   0.078125GB
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27017
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[2, 4, 9]}, minWireVersion=0, maxWireVersion=0, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=505482}
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27017
Apr 18, 2016 10:17:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 19156.0
[OVERALL], Throughput(ops/sec), 5220.296512841929
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4318.0
[CLEANUP], MinLatency(us), 4316.0
[CLEANUP], MaxLatency(us), 4319.0
[CLEANUP], 95thPercentileLatency(us), 4319.0
[CLEANUP], 99thPercentileLatency(us), 4319.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 184.56279
[INSERT], MinLatency(us), 81.0
[INSERT], MaxLatency(us), 443135.0
[INSERT], 95thPercentileLatency(us), 267.0
[INSERT], 99thPercentileLatency(us), 564.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ sudo docker run -p 27018:27017 --name some-mongo -v /my/own/datadir:/data/db -d mongo:3.2.4 --storageEngine wiredTiger
sudo: unable to resolve host yscb-machine
07dc5ad78673dd3d0f4a9c877c615a30687d735a558d046aceeedc7a7faca352
ubuntu@yscb-machine:~/YCSB$ mongo -host localhost:27018
MongoDB shell version: 2.4.9
connecting to: localhost:27018/test
Server has startup warnings:
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten]
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten]
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-04-18T22:17:37.705+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-18T22:17:37.705+0000 I CONTROL  [initandlisten]
> show dbs
local   0.000030517578125GB
ycsb    0.11359024047851562GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
Loading workload...
Starting test.
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27018], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27018
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27018, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27018
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27018, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=792594}
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27018
Apr 18, 2016 10:19:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27018 because the pool has been closed.
[OVERALL], RunTime(ms), 28361.0
[OVERALL], Throughput(ops/sec), 3525.9687599167873
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4850.0
[CLEANUP], MinLatency(us), 4848.0
[CLEANUP], MaxLatency(us), 4851.0
[CLEANUP], 95thPercentileLatency(us), 4851.0
[CLEANUP], 99thPercentileLatency(us), 4851.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 276.69879
[INSERT], MinLatency(us), 146.0
[INSERT], MaxLatency(us), 113535.0
[INSERT], 95thPercentileLatency(us), 456.0
[INSERT], 99thPercentileLatency(us), 761.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
> show dbs
local   0.078125GB
ycsb    0.453125GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
e{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:5}] to localhost:27017
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[2, 4, 9]}, minWireVersion=0, maxWireVersion=0, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=484265}
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:6}] to localhost:27017
Apr 18, 2016 10:21:30 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:6}] to localhost:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 18731.0
[OVERALL], Throughput(ops/sec), 5338.743259836634
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4514.0
[CLEANUP], MinLatency(us), 4512.0
[CLEANUP], MaxLatency(us), 4515.0
[CLEANUP], 95thPercentileLatency(us), 4515.0
[CLEANUP], 99thPercentileLatency(us), 4515.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 179.96029
[INSERT], MinLatency(us), 81.0
[INSERT], MaxLatency(us), 660991.0
[INSERT], 95thPercentileLatency(us), 261.0
[INSERT], 99thPercentileLatency(us), 515.0
[INSERT], Return=OK, 100000
```


Docker run --host net 
```
[OVERALL], RunTime(ms), 62323.0
[OVERALL], Throughput(ops/sec), 1604.5440688028498
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2671.0
[CLEANUP], MinLatency(us), 2670.0
[CLEANUP], MaxLatency(us), 2671.0
[CLEANUP], 95thPercentileLatency(us), 2671.0
[CLEANUP], 99thPercentileLatency(us), 2671.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 615.95027
[INSERT], MinLatency(us), 337.0
[INSERT], MaxLatency(us), 205055.0
[INSERT], 95thPercentileLatency(us), 937.0
[INSERT], 99thPercentileLatency(us), 1321.0
[INSERT], Return=OK, 100000
```
docker run -p 27017:27017

```
[OVERALL], RunTime(ms), 65773.0
[OVERALL], Throughput(ops/sec), 1520.3807033281134
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3103.0
[CLEANUP], MinLatency(us), 3102.0
[CLEANUP], MaxLatency(us), 3103.0
[CLEANUP], 95thPercentileLatency(us), 3103.0
[CLEANUP], 99thPercentileLatency(us), 3103.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 650.82507
[INSERT], MinLatency(us), 363.0
[INSERT], MaxLatency(us), 205183.0
[INSERT], 95thPercentileLatency(us), 966.0
[INSERT], 99thPercentileLatency(us), 1254.0
[INSERT], Return=OK, 100000
```


### Kubernetes 1.2.2 tests and effects of increasing number of masters in cluster#

#### Cluster size: 3 masters

```
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.24:31715/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.24:31715/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.24:31715/ycsb -load
Loading workload...
Starting test.
May 08, 2016 5:53:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[172.17.13.24:31715], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://172.17.13.24:31715/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 08, 2016 5:53:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=172.17.13.24:31715, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 08, 2016 5:53:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to 172.17.13.24:31715
May 08, 2016 5:53:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=172.17.13.24:31715, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=1845555}
May 08, 2016 5:53:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.24:31715
May 08, 2016 6:11:24 PM com.mongodb.diagnostics.logging.JULLogger log
WARNING: Got socket exception on connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.24:31715. All connections to 172.17.13.24:31715 will be closed.
May 08, 2016 6:11:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.24:31715 because there was a socket exception raised on another connection from this                         pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 1102866.0
[OVERALL], Throughput(ops/sec), 88.38154408604491
[TOTAL_GCS_PS_Scavenge], Count, 42.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 170.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.015414383977745255
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 42.0
[TOTAL_GC_TIME], Time(ms), 170.0
[TOTAL_GC_TIME_%], Time(%), 0.015414383977745255
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3821.0
[CLEANUP], MinLatency(us), 3820.0
[CLEANUP], MaxLatency(us), 3821.0
[CLEANUP], 95thPercentileLatency(us), 3821.0
[CLEANUP], 99thPercentileLatency(us), 3821.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 41584.0
[INSERT-FAILED], MinLatency(us), 41568.0
[INSERT-FAILED], MaxLatency(us), 41599.0
[INSERT-FAILED], 95thPercentileLatency(us), 41599.0
[INSERT-FAILED], 99thPercentileLatency(us), 41599.0
[INSERT], Operations, 97473.0
[INSERT], AverageLatency(us), 11297.00031803679
[INSERT], MinLatency(us), 535.0
[INSERT], MaxLatency(us), 6258687.0
[INSERT], 95thPercentileLatency(us), 6251.0
[INSERT], 99thPercentileLatency(us), 68671.0
[INSERT], Return=OK, 97473
[INSERT], Return=ERROR, 1
```

```

05:44:21 PM     all     59.47      0.05     23.90      0.05      0.00     16.52
05:44:41 PM     all     58.68      0.00     23.20      0.05      0.00     18.07
05:45:01 PM     all     60.25      0.00     24.33      0.05      0.00     15.37
05:45:21 PM     all     60.20      0.00     23.59      0.15      0.00     16.05
05:45:41 PM     all     57.01      0.00     26.14      0.05      0.00     16.80
05:46:01 PM     all     55.03      0.00     23.74      0.10      0.00     21.13
05:46:21 PM     all     59.75      0.00     24.80      0.05      0.00     15.40
05:46:41 PM     all     58.84      0.00     25.00      0.00      0.00     16.16
05:47:01 PM     all     57.67      0.00     24.94      0.05      0.00     17.35
05:47:21 PM     all     58.43      0.05     24.81      0.30      0.00     16.41
05:47:41 PM     all     59.67      0.00     25.60      0.00      0.00     14.73
05:48:01 PM     all     58.45      0.05     23.39      0.20      0.00     17.91
05:48:21 PM     all     56.62      0.00     23.96      0.10      0.00     19.31
05:48:41 PM     all     60.30      0.00     25.05      0.05      0.00     14.60
05:49:01 PM     all     56.33      0.00     23.99      0.05      0.00     19.64
05:49:21 PM     all     55.00      0.00     22.19      0.05      0.00     22.75
05:49:41 PM     all     59.78      0.00     23.31      0.00      0.00     16.91
05:50:01 PM     all     57.99      0.00     23.66      0.35      0.00     18.00
05:50:21 PM     all     58.66      0.05     22.96      0.00      0.00     18.33
05:50:41 PM     all     54.73      0.00     23.09      0.05      0.00     22.13

05:50:41 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
05:51:01 PM     all     56.52      0.05     23.54      0.15      0.00     19.74
05:51:21 PM     all     57.83      0.00     23.26      0.00      0.00     18.91
05:51:41 PM     all     58.59      0.00     24.13      0.05      0.00     17.23
05:52:02 PM     all     60.01      0.00     23.19      0.15      0.00     16.65
05:52:21 PM     all     59.94      0.00     24.91      0.00      0.00     15.15
05:52:42 PM     all     58.52      0.00     25.35      0.20      0.00     15.93
...
05:53:01 PM     all     59.68      0.00     24.88      0.05      0.00     15.38
05:53:21 PM     all     61.13      0.00     30.57      1.42      0.00      6.88
05:53:41 PM     all     63.63      0.00     31.08      0.92      0.00      4.37
05:54:01 PM     all     63.04      0.00     30.61      1.06      0.00      5.30
05:54:21 PM     all     61.31      0.00     30.81      1.41      0.00      6.46
05:54:41 PM     all     63.61      0.00     31.22      0.91      0.00      4.26
05:55:01 PM     all     59.80      0.00     37.33      1.68      0.00      1.19
05:55:21 PM     all     64.22      0.05     30.21      1.72      0.00      3.80
05:55:41 PM     all     62.14      0.00     32.89      1.22      0.00      3.75
05:56:02 PM     all     57.50      0.05     38.11      2.75      0.00      1.59
05:56:22 PM     all     40.07      0.00     48.67     11.26      0.00      0.00
05:56:42 PM     all     15.15      0.00     62.03     22.82      0.00      0.00
05:57:01 PM     all     10.35      0.00     63.22     26.44      0.00      0.00
05:57:22 PM     all      5.96      0.05     63.42     30.57      0.00      0.00
05:57:42 PM     all      7.97      0.00     60.73     31.30      0.00      0.00
05:58:03 PM     all      7.98      0.00     56.77     35.25      0.00      0.00

05:58:03 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
05:58:23 PM     all     11.61      0.05     52.00     36.34      0.00      0.00
05:58:43 PM     all      9.77      0.00     49.95     40.29      0.00      0.00
05:59:02 PM     all      8.14      0.00     51.71     40.15      0.00      0.00
05:59:25 PM     all      6.53      0.00     64.93     28.53      0.00      0.00
05:59:42 PM     all      8.13      0.06     64.80     27.00      0.00      0.00
06:00:04 PM     all      6.56      0.05     68.85     24.55      0.00      0.00
06:00:26 PM     all      7.62      0.00     84.31      8.07      0.00      0.00
06:00:44 PM     all      5.91      0.00     71.73     22.36      0.00      0.00
06:01:04 PM     all      8.46      0.00     61.52     30.03      0.00      0.00
06:01:23 PM     all     16.13      0.00     72.33     11.54      0.00      0.00
06:01:43 PM     all     54.49      0.00     42.33      1.01      0.00      2.17
06:02:02 PM     all     21.73      0.00     50.43     27.79      0.00      0.05
06:02:23 PM     all      9.67      0.05     58.57     31.71      0.00      0.00
06:02:43 PM     all      6.28      0.00     54.34     39.38      0.00      0.00
06:03:03 PM     all     12.85      0.05     56.42     30.68      0.00      0.00
06:03:24 PM     all      7.27      0.00     61.60     31.13      0.00      0.00
06:03:44 PM     all      6.87      0.00     64.20     28.93      0.00      0.00
06:04:04 PM     all      7.87      0.05     52.05     40.03      0.00      0.00
06:04:24 PM     all      5.54      0.00     67.15     27.31      0.00      0.00
06:04:43 PM     all      7.37      0.00     49.07     43.56      0.00      0.00
06:05:02 PM     all     17.68      0.06     51.66     30.61      0.00      0.00
06:05:23 PM     all     10.29      0.00     57.52     32.19      0.00      0.00

06:05:23 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
06:05:43 PM     all      7.45      0.00     44.60     47.95      0.00      0.00
06:06:03 PM     all      7.05      0.05     63.67     29.23      0.00      0.00
06:06:22 PM     all      4.81      0.00     70.45     24.74      0.00      0.00
06:06:43 PM     all      6.34      0.00     74.60     19.06      0.00      0.00
06:07:07 PM     all      6.11      0.00     66.91     26.98      0.00      0.00
06:07:27 PM     all      6.06      0.05     82.51     11.39      0.00      0.00
06:07:48 PM     all      4.59      0.00     83.03     12.38      0.00      0.00
06:08:04 PM     all      9.19      0.00     71.93     18.88      0.00      0.00
06:08:26 PM     all      4.39      0.00     86.23      9.38      0.00      0.00
06:08:44 PM     all      4.61      0.00     76.93     18.46      0.00      0.00
06:09:02 PM     all      5.62      0.00     71.49     22.89      0.00      0.00
06:09:23 PM     all      5.64      0.00     75.01     19.35      0.00      0.00
06:09:44 PM     all      6.61      0.00     76.63     16.76      0.00      0.00
06:10:07 PM     all      6.28      0.00     90.40      3.32      0.00      0.00
06:10:27 PM     all      5.10      0.00     90.79      4.11      0.00      0.00
06:10:48 PM     all      4.05      0.00     87.26      8.69      0.00      0.00
06:11:05 PM     all      8.73      0.06     81.60      9.61      0.00      0.00
06:11:24 PM     all     22.47      0.00     65.25     12.28      0.00      0.00
06:11:44 PM     all     50.94      0.00     42.49      0.66      0.00      5.92
06:12:02 PM     all     60.84      0.00     24.76      0.41      0.00     13.98
06:12:22 PM     all     58.00      0.05     27.11      0.05      0.00     14.79
06:12:42 PM     all     59.72      0.00     26.67      0.05      0.00     13.56

06:12:42 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
06:13:01 PM     all     57.98      0.00     27.17      0.05      0.00     14.80
06:13:21 PM     all     59.02      0.05     23.86      0.05      0.00     17.02
06:13:41 PM     all     57.02      0.00     23.45      0.15      0.00     19.38
06:14:01 PM     all     58.37      0.00     23.68      0.00      0.00     17.95
06:14:21 PM     all     62.01      0.05     24.33      0.00      0.00     13.61
06:14:41 PM     all     58.67      0.00     24.28      0.10      0.00     16.94
06:15:01 PM     all     58.32      0.00     24.44      0.10      0.00     17.14
06:15:21 PM     all     56.41      0.00     24.27      0.10      0.00     19.22
06:15:41 PM     all     57.86      0.00     24.10      0.05      0.00     17.99
06:16:01 PM     all     54.15      0.00     22.78      0.05      0.00     23.03
06:16:21 PM     all     59.04      0.05     24.05      0.15      0.00     16.71
06:16:41 PM     all     59.79      0.00     24.08      0.40      0.00     15.73
06:17:01 PM     all     57.69      0.00     23.36      0.05      0.00     18.90
06:17:21 PM     all     55.01      0.05     23.31      0.05      0.00     21.59
06:17:41 PM     all     59.92      0.00     23.12      0.00      0.00     16.96
06:18:01 PM     all     57.43      0.00     24.48      0.00      0.00     18.09
06:18:21 PM     all     54.67      0.00     23.52      0.10      0.00     21.71
06:18:41 PM     all     58.45      0.00     24.09      0.00      0.00     17.46
06:19:01 PM     all     57.89      0.00     22.82      0.00      0.00     19.28
06:19:21 PM     all     56.42      0.10     22.77      0.10      0.00     20.60
06:19:41 PM     all     59.79      0.00     23.61      0.05      0.00     16.55
06:20:01 PM     all     60.50      0.00     23.01      0.05      0.00     16.44
```


#### Cluster size: 4 masters

```
ubuntu@juju-openstack2-machine-6:~$ kubectl get nodes
NAME            STATUS    AGE
172.17.13.24    Ready     2d
172.17.13.240   Ready     2d
172.17.13.243   Ready     2d
172.17.13.247   Ready     2d
```

##### Mongo Pod deployed on c1m1 instance (as all above tests)

```
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb -load
Loading workload...
Starting test.
May 08, 2016 11:05:01 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[172.17.13.247:31715], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://172.17.13.247:31715/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 08, 2016 11:05:01 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=172.17.13.247:31715, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 08, 2016 11:05:01 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to 172.17.13.247:31715
May 08, 2016 11:05:01 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=172.17.13.247:31715, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=2300385}
May 08, 2016 11:05:01 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715
May 08, 2016 11:13:19 AM com.mongodb.diagnostics.logging.JULLogger log
WARNING: Got socket exception on connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715. All connections to 172.17.13.247:31715 will be closed.
May 08, 2016 11:13:19 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715 because there was a socket exception raised on another connection from this pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 498108.0
[OVERALL], Throughput(ops/sec), 125.92851349506533
[TOTAL_GCS_PS_Scavenge], Count, 26.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 115.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.02308736258000273
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 26.0
[TOTAL_GC_TIME], Time(ms), 115.0
[TOTAL_GC_TIME_%], Time(%), 0.02308736258000273
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3311.0
[CLEANUP], MinLatency(us), 3310.0
[CLEANUP], MaxLatency(us), 3311.0
[CLEANUP], 95thPercentileLatency(us), 3311.0
[CLEANUP], 99thPercentileLatency(us), 3311.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 39728.0
[INSERT-FAILED], MinLatency(us), 39712.0
[INSERT-FAILED], MaxLatency(us), 39743.0
[INSERT-FAILED], 95thPercentileLatency(us), 39743.0
[INSERT-FAILED], 99thPercentileLatency(us), 39743.0
[INSERT], Operations, 62726.0
[INSERT], AverageLatency(us), 7918.357300003188
[INSERT], MinLatency(us), 534.0
[INSERT], MaxLatency(us), 2418687.0
[INSERT], 95thPercentileLatency(us), 4727.0
[INSERT], 99thPercentileLatency(us), 23215.0
[INSERT], Return=OK, 62726
[INSERT], Return=ERROR, 1
ubuntu@ycsb-2:~/YCSB$ mongo -host 172.17.13.247:31715
MongoDB shell version: 3.2.6
connecting to: 172.17.13.247:31715/test
Server has startup warnings:
2016-05-08T11:13:42.678+0000 I CONTROL  [initandlisten]
2016-05-08T11:13:42.685+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-08T11:13:42.685+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-08T11:13:42.686+0000 I CONTROL  [initandlisten]
2016-05-08T11:13:42.686+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-08T11:13:42.686+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-08T11:13:42.687+0000 I CONTROL  [initandlisten]
> show dbs
local  0.000GB
ycsb   0.073GB
yscb   0.048GB
> use ycsb
switched to db ycsb
> db.dropDatabasse()
2016-05-08T11:14:41.012+0000 E QUERY    [thread1] TypeError: db.dropDatabasse is not a function :
@(shell):1:1

> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
> use yscb
switched to db yscb
> db.dropDatabase()
{ "dropped" : "yscb", "ok" : 1 }
> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:31715/ycsb -load
Loading workload...
Starting test.
May 08, 2016 11:15:27 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[172.17.13.247:31715], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://172.17.13.247:31715/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 08, 2016 11:15:27 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=172.17.13.247:31715, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 08, 2016 11:15:27 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to 172.17.13.247:31715
May 08, 2016 11:15:27 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=172.17.13.247:31715, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=3318710}
May 08, 2016 11:15:27 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715
May 08, 2016 11:23:22 AM com.mongodb.diagnostics.logging.JULLogger log
WARNING: Got socket exception on connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715. All connections to 172.17.13.247:31715 will be closed.
May 08, 2016 11:23:22 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.247:31715 because there was a socket exception raised on another connection from this pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 475009.0
[OVERALL], Throughput(ops/sec), 148.001406289144
[TOTAL_GCS_PS_Scavenge], Count, 29.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 121.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.025473201560391488
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 29.0
[TOTAL_GC_TIME], Time(ms), 121.0
[TOTAL_GC_TIME_%], Time(%), 0.025473201560391488
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3797.0
[CLEANUP], MinLatency(us), 3796.0
[CLEANUP], MaxLatency(us), 3797.0
[CLEANUP], 95thPercentileLatency(us), 3797.0
[CLEANUP], 99thPercentileLatency(us), 3797.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 464768.0
[INSERT-FAILED], MinLatency(us), 464640.0
[INSERT-FAILED], MaxLatency(us), 464895.0
[INSERT-FAILED], 95thPercentileLatency(us), 464895.0
[INSERT-FAILED], 99thPercentileLatency(us), 464895.0
[INSERT], Operations, 70302.0
[INSERT], AverageLatency(us), 6729.503982816989
[INSERT], MinLatency(us), 502.0
[INSERT], MaxLatency(us), 1.5335423E7
[INSERT], 95thPercentileLatency(us), 5079.0
[INSERT], 99thPercentileLatency(us), 14991.0
[INSERT], Return=OK, 70302
[INSERT], Return=ERROR, 1
```

```
10:58:42 AM     all     49.60      0.00     18.52      0.05      0.00     31.83
10:59:01 AM     all     45.29      0.05     18.06      0.11      0.00     36.49
10:59:21 AM     all     51.45      0.05     18.00      0.15      0.00     30.35
10:59:41 AM     all     47.51      0.00     19.07      0.20      0.00     33.22
11:00:01 AM     all     49.48      0.00     18.87      0.10      0.00     31.55
11:00:21 AM     all     49.17      0.00     19.50      0.05      0.00     31.28
11:00:41 AM     all     46.60      0.00     18.62      0.05      0.00     34.73
11:01:01 AM     all     46.21      0.00     18.77      0.10      0.00     34.92
11:01:21 AM     all     48.34      0.00     18.70      0.05      0.00     32.91
11:01:41 AM     all     48.43      0.00     18.33      0.05      0.00     33.18
11:02:01 AM     all     48.40      0.00     18.80      0.05      0.00     32.75
11:02:21 AM     all     46.81      0.00     19.86      0.45      0.00     32.88
11:02:41 AM     all     45.91      0.05     19.99      0.10      0.00     33.95
11:03:01 AM     all     48.97      0.00     20.46      1.40      0.00     29.16
11:03:21 AM     all     45.76      0.00     18.37      0.05      0.00     35.82
11:03:41 AM     all     49.02      0.05     19.10      0.00      0.00     31.83
11:04:01 AM     all     46.21      0.00     19.09      0.55      0.00     34.15
11:04:21 AM     all     48.89      0.05     18.06      0.25      0.00     32.75
11:04:41 AM     all     47.28      0.00     18.36      0.70      0.00     33.65
11:05:01 AM     all     50.45      0.00     18.52      0.00      0.00     31.03
11:05:21 AM     all     50.74      0.05     28.33      3.62      0.00     17.25
11:05:41 AM     all     54.62      0.00     29.27      3.15      0.00     12.96
11:06:01 AM     all     54.35      0.00     29.81      2.97      0.00     12.87
11:06:21 AM     all     56.03      0.00     29.68      2.93      0.00     11.36
11:06:41 AM     all     55.20      0.00     31.31      4.55      0.00      8.94
11:07:02 AM     all     54.11      0.05     33.51      8.81      0.00      3.51

11:07:02 AM     CPU     %user     %nice   %system   %iowait    %steal     %idle
11:07:22 AM     all     33.40      0.00     45.75     20.85      0.00      0.00
11:07:42 AM     all      9.44      0.05     50.08     40.43      0.00      0.00
11:08:02 AM     all      8.20      0.00     43.29     48.51      0.00      0.00
11:08:22 AM     all      7.75      0.05     42.44     49.76      0.00      0.00
11:08:43 AM     all      7.61      0.05     40.31     52.02      0.00      0.00
11:09:02 AM     all      7.92      0.00     41.71     50.37      0.00      0.00
11:09:22 AM     all     10.47      0.00     42.57     46.96      0.00      0.00
11:09:42 AM     all      7.83      0.00     46.33     45.84      0.00      0.00
11:10:01 AM     all      9.35      0.00     45.54     45.11      0.00      0.00
11:10:22 AM     all      6.08      0.00     43.12     50.80      0.00      0.00
11:10:42 AM     all      9.14      0.00     45.16     45.70      0.00      0.00
11:11:02 AM     all      7.26      0.05     43.92     48.76      0.00      0.00
11:11:22 AM     all     11.78      0.00     40.99     47.23      0.00      0.00
11:11:42 AM     all     10.44      0.00     44.62     44.94      0.00      0.00
11:12:01 AM     all      9.62      0.05     43.79     46.54      0.00      0.00
11:12:22 AM     all      6.44      0.00     43.02     50.54      0.00      0.00
11:12:42 AM     all      6.79      0.00     43.29     49.92      0.00      0.00
11:13:02 AM     all      7.41      0.00     40.34     52.25      0.00      0.00
11:13:22 AM     all     31.53      0.00     40.03     28.33      0.00      0.10
11:13:42 AM     all     53.60      0.00     29.84      2.53      0.00     14.03
11:14:01 AM     all     52.58      0.00     21.41      2.90      0.00     23.10
11:14:21 AM     all     52.70      0.00     21.33      0.81      0.00     25.16
11:14:41 AM     all     53.61      0.00     20.49      0.30      0.00     25.59
11:15:01 AM     all     50.93      0.00     20.25      1.91      0.00     26.90
11:15:21 AM     all     50.65      0.00     21.45      0.30      0.00     27.59
11:15:41 AM     all     57.96      0.05     25.06      1.97      0.00     14.96
11:16:01 AM     all     60.29      0.05     27.96      2.95      0.00      8.74
11:16:21 AM     all     59.70      0.00     29.57      1.69      0.00      9.04
11:16:41 AM     all     59.64      0.00     29.19      2.49      0.00      8.68
11:17:01 AM     all     58.27      0.00     30.69      1.98      0.00      9.06
11:17:21 AM     all     58.79      0.00     30.69      2.64      0.00      7.88
11:17:41 AM     all     58.33      0.05     32.35      2.73      0.00      6.53
11:18:01 AM     all     57.19      0.00     35.99      6.46      0.00      0.36
11:18:21 AM     all     18.40      0.05     49.29     32.25      0.00      0.00
11:18:41 AM     all      6.68      0.00     48.38     44.94      0.00      0.00
11:19:01 AM     all      7.57      0.00     48.56     43.87      0.00      0.00
11:19:23 AM     all      6.87      0.05     44.46     48.63      0.00      0.00
11:19:42 AM     all      6.82      0.00     53.85     39.32      0.00      0.00
11:20:02 AM     all      9.76      0.00     44.44     45.80      0.00      0.00
11:20:22 AM     all      8.85      0.05     50.42     40.68      0.00      0.00
11:20:42 AM     all      5.98      0.00     62.93     31.09      0.00      0.00
11:21:02 AM     all      6.45      0.00     56.79     36.76      0.00      0.00
11:21:43 AM     all      7.01      0.00     70.88     22.12      0.00      0.00
11:22:02 AM     all      7.61      0.00     49.62     42.77      0.00      0.00
11:22:22 AM     all      8.47      0.00     63.96     27.56      0.00      0.00
11:22:42 AM     all      8.43      0.05     52.33     39.18      0.00      0.00
11:23:01 AM     all      7.08      0.00     48.10     44.82      0.00      0.00
11:23:21 AM     all     28.61      0.00     38.54     32.01      0.00      0.85

11:23:21 AM     CPU     %user     %nice   %system   %iowait    %steal     %idle
11:23:41 AM     all     51.00      0.00     29.64      5.52      0.00     13.84
11:24:01 AM     all     47.38      0.00     22.48      2.33      0.00     27.82
11:24:21 AM     all     47.52      0.05     19.88      0.10      0.00     32.45
11:24:41 AM     all     49.17      0.00     20.77      0.30      0.00     29.75
11:25:01 AM     all     48.78      0.00     20.27      0.10      0.00     30.85
11:25:21 AM     all     49.30      0.00     20.15      0.15      0.00     30.40
11:25:41 AM     all     48.90      0.00     21.31      0.15      0.00     29.64
11:26:01 AM     all     49.10      0.00     19.59      0.10      0.00     31.21
11:26:22 AM     all     48.18      0.00     19.04      0.10      0.00     32.68
11:26:41 AM     all     45.76      0.00     19.86      0.05      0.00     34.33
11:27:01 AM     all     47.27      0.00     19.35      0.05      0.00     33.33
11:27:21 AM     all     47.31      0.00     20.29      0.15      0.00     32.25
11:27:41 AM     all     45.79      0.00     20.49      0.55      0.00     33.17
11:28:01 AM     all     46.97      0.00     21.34      0.00      0.00     31.69
11:28:21 AM     all     48.20      0.00     21.69      1.45      0.00     28.66
11:28:41 AM     all     49.25      0.05     20.98      0.15      0.00     29.58
Average:        all     42.61      0.01     23.11      5.79      0.00     28.48
```

```
11:00:01 AM     78628    939080     92.27      5088     81076   2860592    281.08    832544     27556       400
11:00:21 AM     79216    938492     92.22      5136     81332   2860508    281.07    832176     27600       340
11:00:41 AM     79780    937928     92.16      5184     81600   2858540    280.88    831896     27652       696
11:01:01 AM     77376    940332     92.40      5224     81852   2862188    281.24    833488     27668       428
11:01:21 AM     78160    939548     92.32      5272     82148   2860232    281.05    833024     27760       656
11:01:41 AM     78908    938800     92.25      5300     82492   2858552    280.88    832700     27852       584
11:02:01 AM     76848    940860     92.45      5348     82764   2860548    281.08    834080     27904       152
11:02:21 AM     76836    940872     92.45      5584     83212   2860520    281.07    835824     26308       600
11:02:41 AM     77556    940152     92.38      5632     83488   2858564    280.88    835552     26380       508
11:03:01 AM     65496    952212     93.56      8232     86368   2867724    281.78    832304     40336       492
11:03:21 AM     66656    951052     93.45      8280     86656   2868988    281.91    832648     39268       420
11:03:41 AM     66860    950848     93.43      8328     87040   2866744    281.69    832632     39320       596
11:04:01 AM     74028    943680     92.73      3388     83536   2974080    292.23    829448     35060       376
11:04:21 AM     73092    944616     92.82      3436     85852   2868712    281.88    829652     35892       424
11:04:41 AM     63600    954108     93.75      3620     96016   2971172    291.95    829736     45880       620
11:05:01 AM     61896    955812     93.92      3664     95712   2870124    282.02    831252     45444       500
11:05:21 AM     76228    941480     92.51      4012     73260   2889176    283.89    830356     32596       312
11:05:41 AM     69544    948164     93.17      2824     68860   2908716    285.81    837200     32892       492
11:06:01 AM     67888    949820     93.33      1816     54224   2933300    288.23    849948     21216       568
11:06:21 AM     71616    946092     92.96      1072     39588   2947564    289.63    853284     15764       624
11:06:41 AM     65384    952324     93.58       628     33032   2958996    290.75    857584     18432       332
11:07:02 AM     72912    944796     92.84      1360     20612   2974272    292.25    867452     10752       412

11:07:02 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
11:07:22 AM     59616    958092     94.14       256     17236   3022548    297.00    880116     13104        76
11:07:42 AM     56092    961616     94.49       136     19316   3032304    297.95    881192     16020         0
11:08:02 AM     60952    956756     94.01       128     11096   3035288    298.25    882880      8568        64
11:08:22 AM     57136    960572     94.39       188     17192   3033776    298.10    881684     13876        52
11:08:43 AM     64152    953556     93.70       200     10056   3041932    298.90    882404      6684        36
11:09:02 AM     61076    956632     94.00       144     11924   3035152    298.23    883724      7840        28
11:09:22 AM     60644    957064     94.04       144     12288   3036156    298.33    882048     10296        32
11:09:42 AM     64252    953456     93.69        84     10544   3033100    298.03    881600      7380        28
11:10:01 AM     65876    951832     93.53       104      5740   3037764    298.49    883320      3076        36
11:10:22 AM     61112    956596     94.00       432     12624   3034768    298.20    883224      8748        44
11:10:42 AM     63552    954156     93.76        56      9164   3035212    298.24    882624      7156         8
11:11:02 AM     60052    957656     94.10       216     12596   3036112    298.33    883328      9308        24
11:11:22 AM     65648    952060     93.55       108      7140   3037180    298.43    883228      4340        68
11:11:42 AM     57004    960704     94.40       172     17304   3034124    298.13    882788     13528        44
11:12:01 AM     61772    955936     93.93       180      8816   3038860    298.60    885288      4992        40
11:12:22 AM     59708    958000     94.13       140     13860   3036092    298.33    882652     10596        24
11:12:42 AM     67988    949720     93.32        68      8168   3043400    299.04    879404      5984        12
11:13:02 AM     62464    955244     93.86       216     12872   3029272    297.66    880060     10260         0
11:13:22 AM    233640    784068     77.04      6120     93396   2519776    247.59    658028     62064      1004
11:13:42 AM    172488    845220     83.05       560     31128   2756108    270.82    765772     15900       524
11:14:01 AM    112104    905604     88.98      1908     65992   2867120    281.72    790848     49976       912
11:14:21 AM    106296    911412     89.56      3912     69584   2867036    281.71    792736     54300       580
11:14:41 AM    104604    913104     89.72      4060     72020   2866096    281.62    793492     55588       792
11:15:01 AM     99140    918568     90.26      4156     75328   2866808    281.69    795216     58580       576
11:15:21 AM     95156    922552     90.65      4248     78972   2972212    292.05    796360     61764       796
11:15:41 AM     82944    934764     91.85      5060     85080   2873624    282.36    803200     67188       592
11:16:01 AM     64236    953472     93.69      6076     88828   2897848    284.74    823356     64452       536
11:16:21 AM     76444    941264     92.49      5588     65844   2916924    286.62    842492     33656       660
11:16:41 AM     67144    950564     93.40      4132     64896   2934892    288.38    856740     29004       612
11:17:01 AM     70920    946788     93.03      1292     48776   2953980    290.26    858048     23264       588
11:17:21 AM     62068    955640     93.90       716     47000   2963008    291.15    867516     23272       308
11:17:41 AM     66532    951176     93.46       696     32412   2972316    292.06    870412     16620       540
11:18:01 AM     64500    953208     93.66       268     19612   2990012    293.80    875180     13632       316
11:18:21 AM     57448    960260     94.36       292     19672   2995788    294.37    879476     16676        36
11:18:41 AM     58732    958976     94.23       124     15400   2999888    294.77    882340     13116        20
11:19:01 AM     59260    958448     94.18       200     11408   3004012    295.17    885096      9028        64
11:19:23 AM     55424    962284     94.55       140     14888   3005272    295.30    885548     12640         0
11:19:42 AM     60600    957108     94.05       200      9380   3004024    295.18    885956      7368         4
11:20:02 AM     58996    958712     94.20       112      6560   3037524    298.47    890100      4040        84
11:20:22 AM     50556    967152     95.03       804     14444   3045636    299.26    890152     12632        36
11:20:42 AM     58196    959512     94.28       148      8024   3052944    299.98    889908      5716        48
11:21:02 AM     55356    962352     94.56       128      8128   3054948    300.18    892276      4884        24
11:21:43 AM     55452    962256     94.55       136      8444   3044860    299.19    893012      4496         4
11:22:02 AM     54768    962940     94.62       216      7392   3046752    299.37    892612      5620        28
11:22:22 AM     58832    958876     94.22        84      6364   3056008    300.28    890808      3360         8
11:22:42 AM     62072    955636     93.90       152      8864   3007652    295.53    885592      6304        56
11:23:01 AM     61192    956516     93.99       188      6268   3049156    299.61    887372      4336        56
11:23:21 AM     73296    944412     92.80      3872     74012   3003704    295.14    821252     58632       656

11:23:21 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
11:23:41 AM    129196    888512     87.31      1972     64804   2864920    281.51    789508     34740      1332
11:24:01 AM    109436    908272     89.25      3112     70484   2869884    281.99    802924     40372       652
11:24:21 AM    105944    911764     89.59      3572     72344   2868204    281.83    805436     41532       140
11:24:41 AM    105556    912152     89.63      3640     73560   2866248    281.64    806612     41332       524
11:25:01 AM    103452    914256     89.83      3688     73904   2868300    281.84    808268     41220       512
11:25:21 AM    103320    914388     89.85      3736     74700   2868216    281.83    808056     41700       552
11:25:41 AM    103736    913972     89.81      3800     75220   2866248    281.64    807816     41972       692
11:26:01 AM    101296    916412     90.05      3848     75796   2869268    281.93    809264     42296       648
11:26:22 AM    101512    916196     90.03      3896     76316   2869252    281.93    809068     42500       332
11:26:41 AM    102216    915492     89.96      3944     76704   2867284    281.74    808776     42620       372
11:27:01 AM    100004    917704     90.17      3980     77056   2869336    281.94    810196     42724       440
11:27:21 AM    100236    917472     90.15      4028     77512   2869264    281.93    809900     42948       260
11:27:41 AM    100760    916948     90.10      4076     77852   2867296    281.74    809660     43016       600
11:28:01 AM     98488    919220     90.32      4124     78156   2869348    281.94    811156     43068       584
11:28:21 AM     70284    947424     93.09      5700     98160   2916048    286.53    830152     52380       640
11:28:41 AM     75560    942148     92.58      6016    103948   2867308    281.74    827604     50132       804
11:29:01 AM     83608    934100     91.78      4856     95392   2869304    281.94    822060     47036       664
11:29:21 AM     84336    933372     91.71      4904     95728   2869276    281.94    821528     47164       600
Average:        76195    941513     92.51      5362     78318   2873671    282.37    832401     34487       450
```

#### Mongo pod test on another c1m1 instance:

```
11:44:21 AM     all     55.90      0.00     20.36      0.00      0.00     23.74
11:44:41 AM     all     56.20      0.05     23.85      0.56      0.00     19.34
11:45:02 AM     all     56.73      0.00     21.18      1.42      0.00     20.67
11:45:22 AM     all     55.58      0.00     19.02      0.10      0.00     25.29
11:45:42 AM     all     56.98      0.00     24.06      2.24      0.00     16.72
11:46:01 AM     all     61.35      0.00     28.58      1.91      0.00      8.17
11:46:21 AM     all     63.90      0.00     28.26      1.27      0.00      6.57
11:46:41 AM     all     62.23      0.00     30.25      1.22      0.00      6.30
11:47:01 AM     all     58.44      0.05     30.79      1.82      0.00      8.90
11:47:21 AM     all     61.42      0.00     29.80      1.42      0.00      7.36
11:47:41 AM     all     62.78      0.00     29.82      1.42      0.00      5.98
11:48:02 AM     all     60.53      0.00     35.38      1.62      0.00      2.46
11:48:22 AM     all     63.68      0.00     30.85      3.29      0.00      2.18
11:48:42 AM     all     57.00      0.00     35.55      4.97      0.00      2.48
11:49:03 AM     all     32.08      0.05     52.71     15.16      0.00      0.00
11:49:23 AM     all      8.70      0.05     49.05     42.19      0.00      0.00
11:49:44 AM     all     10.81      0.05     52.32     36.82      0.00      0.00
11:50:05 AM     all      7.14      0.00     57.66     35.20      0.00      0.00
11:50:25 AM     all      6.00      0.00     65.61     28.40      0.00      0.00
11:50:46 AM     all      7.17      0.00     61.85     30.98      0.00      0.00
11:51:03 AM     all      7.62      0.00     65.88     26.50      0.00      0.00
11:51:24 AM     all      7.64      0.05     68.23     24.08      0.00      0.00
11:51:47 AM     all      5.29      0.00     69.09     25.62      0.00      0.00
11:52:04 AM     all      5.15      0.00     67.24     27.61      0.00      0.00
11:52:24 AM     all      6.39      0.05     72.31     21.26      0.00      0.00
11:52:45 AM     all      5.69      0.00     67.03     27.27      0.00      0.00
11:53:04 AM     all      7.41      0.00     55.39     37.21      0.00      0.00
11:53:24 AM     all      7.96      0.00     64.03     28.01      0.00      0.00
11:53:46 AM     all      8.66      0.00     67.82     23.51      0.00      0.00
11:54:02 AM     all      4.78      0.00     64.59     30.63      0.00      0.00
11:54:22 AM     all      6.84      0.00     73.87     19.29      0.00      0.00
11:54:43 AM     all      5.10      0.05     67.36     27.49      0.00      0.00
11:55:05 AM     all      5.75      0.00     80.66     13.58      0.00      0.00
11:55:26 AM     all      5.36      0.00     88.79      5.84      0.00      0.00
11:55:45 AM     all      8.03      0.00     83.24      8.73      0.00      0.00
11:56:04 AM     all      8.78      0.00     67.10     24.11      0.00      0.00
11:56:22 AM     all     21.69      0.06     64.45     13.80      0.00      0.00
11:56:42 AM     all     49.40      0.00     47.64      1.71      0.00      1.26
11:57:02 AM     all     59.04      0.00     23.51      1.22      0.00     16.22
11:57:22 AM     all     55.60      0.00     22.35      0.25      0.00     21.79
Average:        all     30.24      0.01     50.05     14.76      0.00      4.94
```

```
11:44:01 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
11:44:21 AM     72388    945320     92.89      9196    109684   2746028    269.82    800392     58940       468
11:44:41 AM     86332    931376     91.52      8996     93088   2752700    270.48    796124     49408       508
11:45:02 AM     85744    931964     91.57      7068     98888   2747152    269.94    792912     53664       564
11:45:22 AM     84780    932928     91.67      7120    101228   2747072    269.93    792260     55508       364
11:45:42 AM     72944    944764     92.83      7864    108196   2752128    270.42    798044     61836       440
11:46:01 AM     72552    945156     92.87      8072     97008   2771364    272.31    803884     56060       568
11:46:21 AM     62184    955524     93.89      6072     98732   2790796    274.22    813568     56980       460
11:46:41 AM     72252    945456     92.90      4240     80148   2809312    276.04    820020     40888       340
11:47:01 AM     70480    947228     93.07      2872     67004   2822572    277.35    829536     32524       472
11:47:21 AM     65456    952252     93.57      2512     61152   2834844    278.55    837580     29812       280
11:47:41 AM     60388    957320     94.07      2120     56912   2844140    279.47    840940     32320       528
11:48:02 AM     68140    949568     93.30      3092     43076   2858480    280.87    849368     24280      1456
11:48:22 AM     69328    948380     93.19       444     34604   2869672    281.97    852584     20436      1000
11:48:42 AM     63096    954612     93.80      1416     30208   2878968    282.89    864712     15424       340
11:49:03 AM     66192    951516     93.50       200     16812   2893144    284.28    863368     13400        16
11:49:23 AM     67764    949944     93.34       248     14424   2893128    284.28    866400      8860        12
11:49:44 AM     61884    955824     93.92       204     16976   2895036    284.47    869024     12620       120
11:50:05 AM     61196    956512     93.99       240     15560   2898736    284.83    868176     13552         0
11:50:25 AM     58408    959300     94.26       340     15480   2903080    285.26    871580     13264        56
11:50:46 AM     58240    959468     94.28       100      9716   2943920    289.27    877864      6768         8
11:51:03 AM     57144    960564     94.39       168      9320   2944880    289.36    878124      7284        16
11:51:24 AM     53720    963988     94.72       192     13144   2947480    289.62    878520     10588        28
11:51:47 AM     58292    959416     94.27        76      9164   2953564    290.22    878376      6632         4
11:52:04 AM     51532    966176     94.94       232     12788   2956912    290.55    882444      7996        40
11:52:24 AM     59284    958424     94.17        60      7956   2937016    288.59    877632      5700        12
11:52:45 AM     55060    962648     94.59       212     12996   2944744    289.35    878148     10220        16
11:53:04 AM     53860    963848     94.71       224     11180   2947420    289.61    879280      9456        12
11:53:24 AM     56572    961136     94.44       220     11004   2908752    285.81    878980      7064        72
11:53:46 AM     53740    963968     94.72       212     13024   2938056    288.69    878136     10980         4
11:54:02 AM     55804    961904     94.52       104      9352   3058612    300.54    879160      7500        52
11:54:22 AM     55000    962708     94.60       208     11020   2948072    289.68    878712      9384        32
11:54:43 AM     51040    966668     94.98       364     13892   2956220    290.48    879912     12108        12
11:55:05 AM     50380    967328     95.05       648     10736   2963076    291.15    881948      9616         4
11:55:26 AM     49484    968224     95.14       212     11340   2965312    291.37    882984      9732         4
11:55:45 AM     52688    965020     94.82       144     11036   2946000    289.47    881628      8344         8
11:56:04 AM     55888    961820     94.51       232     11992   2957860    290.64    876064      9976         8
11:56:22 AM    101748    915960     90.00      7200     82148   2911012    286.04    771136     69116       532
11:56:42 AM    182676    835032     82.05      2240     63536   2752268    270.44    712984     47104      1416
11:57:02 AM    118928    898780     88.31      2892     72488   2755808    270.79    767968     55416       612
11:57:22 AM    110500    907208     89.14      3472     73812   2759244    271.12    776612     55436       660
11:57:42 AM    107280    910428     89.46      3896     77380   2757276    270.93    776552     59008       652
11:58:01 AM    103332    914376     89.85      3976     79696   2757916    270.99    778228     60968       380
11:58:21 AM    103388    914320     89.84      4024     80136   2759256    271.12    778364     60896       416
Average:        71560    946148     92.97      2410     43675   2869280    281.94    840470     28071       302
```
```
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to 172.17.13.24:31715 because there was a socket exception raised on another connection from this pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 653525.0
[OVERALL], Throughput(ops/sec), 127.7472170154164
[TOTAL_GCS_PS_Scavenge], Count, 36.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 164.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.02509467885696798
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 36.0
[TOTAL_GC_TIME], Time(ms), 164.0
[TOTAL_GC_TIME_%], Time(%), 0.02509467885696798
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3497.0
[CLEANUP], MinLatency(us), 3496.0
[CLEANUP], MaxLatency(us), 3497.0
[CLEANUP], 95thPercentileLatency(us), 3497.0
[CLEANUP], 99thPercentileLatency(us), 3497.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 122080.0
[INSERT-FAILED], MinLatency(us), 122048.0
[INSERT-FAILED], MaxLatency(us), 122111.0
[INSERT-FAILED], 95thPercentileLatency(us), 122111.0
[INSERT-FAILED], 99thPercentileLatency(us), 122111.0
[INSERT], Operations, 83486.0
[INSERT], AverageLatency(us), 7807.821119708694
[INSERT], MinLatency(us), 502.0
[INSERT], MaxLatency(us), 5820415.0
[INSERT], 95thPercentileLatency(us), 5843.0
[INSERT], 99thPercentileLatency(us), 19919.0
[INSERT], Return=OK, 83486
[INSERT], Return=ERROR, 1
```


##### Mongo Pod deployed on c4m8 instance

```
10:46:01 AM     all     18.26      0.01     26.32      0.88      0.00     54.53
10:46:21 AM     all     19.10      0.00     25.92      0.95      0.00     54.03
10:46:41 AM     all     17.81      0.04     25.76      0.70      0.00     55.70
10:47:01 AM     all     18.69      0.00     25.23      0.79      0.00     55.29
10:47:21 AM     all     17.88      0.00     25.87      1.36      0.00     54.89
10:47:41 AM     all     17.60      0.01     27.98      0.58      0.00     53.82
10:48:01 AM     all     19.93      0.00     26.22      1.17      0.00     52.68
10:48:21 AM     all     20.93      0.00     28.87      3.16      0.00     47.05
10:48:41 AM     all     22.32      0.01     29.83      3.34      0.00     44.49
10:49:01 AM     all     22.10      0.01     30.48      4.40      0.00     43.00
10:49:21 AM     all     22.93      0.00     30.03      4.16      0.00     42.88
10:49:41 AM     all     23.11      0.00     29.27      2.67      0.00     44.95
10:50:01 AM     all     22.07      0.00     29.84      3.67      0.00     44.42
10:50:21 AM     all     23.00      0.01     30.92      3.32      0.00     42.75
10:50:41 AM     all     21.83      0.00     29.31      3.56      0.00     45.30
Average:        all     20.06      0.01     27.72      2.14      0.00     50.08
```

```
10:45:41 AM   3386360   4790296     58.59    178944   3099840   3851960     47.11   3385316    885000       680
10:46:01 AM   3381088   4795568     58.65    178944   3100088   3849648     47.08   3390112    885248       564
10:46:21 AM   3381740   4794916     58.64    178944   3100312   3848656     47.07   3389324    885212       456
10:46:41 AM   3382828   4793828     58.63    178944   3100540   3847264     47.05   3388984    885028       336
10:47:01 AM   3384844   4791812     58.60    178944   3100756   3849872     47.08   3387664    885028       616
10:47:21 AM   3383436   4793220     58.62    178944   3100980   3859588     47.20   3388560    885036       468
10:47:41 AM   3509368   4667288     57.08    178944   2979600   3850844     47.10   3383220    767184       468
10:48:01 AM   3503744   4672912     57.15    178944   2980208   3859232     47.20   3387544    767456       264
10:48:21 AM   3483324   4693332     57.40    178944   3001316   3851424     47.10   3389400    786576       716
10:48:41 AM   3467712   4708944     57.59    178944   3017284   3851688     47.11   3390540    800452       388
10:49:01 AM   3452200   4724456     57.78    178944   3034244   3852140     47.11   3390316    815480       524
10:49:21 AM   3489912   4686744     57.32    178944   2995844   3855764     47.16   3380852    785820      1560
10:49:41 AM   3471980   4704676     57.54    178944   3011612   3851276     47.10   3386644    799280      1428
10:50:01 AM   3455412   4721244     57.74    178944   3026504   3855784     47.16   3389588    812388       492
10:50:21 AM   3397128   4779528     58.45    178948   3086896   3852976     47.12   3388640    870224       484
10:50:41 AM   3381580   4795076     58.64    178948   3101852   3854752     47.14   3392068    883168       592
10:51:01 AM   3377012   4799644     58.70    178948   3104912   3841832     46.99   3394692    885900       376
10:51:21 AM   3358388   4818268     58.93    178948   3126200   3850060     47.09   3391524    905844       648
10:51:41 AM   3354972   4821684     58.97    178948   3126440   3850532     47.09   3394812    905876       464
10:52:01 AM   3356016   4820640     58.96    178948   3126664   3846668     47.04   3394308    905868       380
10:52:21 AM   3356584   4820072     58.95    178948   3126884   3850276     47.09   3393320    905864       568
10:52:41 AM   3357448   4819208     58.94    178948   3127104   3846372     47.04   3393572    905860       352
10:53:01 AM   3354612   4822044     58.97    178948   3127344   3849572     47.08   3395600    906104       728
10:53:21 AM   3353320   4823336     58.99    178948   3127584   3852016     47.11   3397512    905896       508
10:53:41 AM   3355588   4821068     58.96    178948   3127804   3852324     47.11   3394856    905884       388
10:54:01 AM   3352528   4824128     59.00    178948   3128020   3846348     47.04   3397236    905884       572
10:54:21 AM   3350492   4826164     59.02    178948   3128240   3851244     47.10   3399676    905888       388
10:54:41 AM   3354584   4822072     58.97    178948   3128492   3856948     47.17   3395204    905924       524
10:55:01 AM   3352572   4824084     59.00    178948   3128708   3851936     47.11   3398176    905912       488

10:55:01 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
10:55:21 AM   3354716   4821940     58.97    178948   3128936   3850064     47.09   3396020    905916       604
10:55:41 AM   3354108   4822548     58.98    178948   3129172   3846176     47.04   3395760    905932       500
```

```
[OVERALL], RunTime(ms), 166019.0
[OVERALL], Throughput(ops/sec), 602.3406959444401
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 145.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08733940091194381
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 145.0
[TOTAL_GC_TIME_%], Time(%), 0.08733940091194381
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10268.0
[CLEANUP], MinLatency(us), 10264.0
[CLEANUP], MaxLatency(us), 10271.0
[CLEANUP], 95thPercentileLatency(us), 10271.0
[CLEANUP], 99thPercentileLatency(us), 10271.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1644.54112
[INSERT], MinLatency(us), 540.0
[INSERT], MaxLatency(us), 478463.0
[INSERT], 95thPercentileLatency(us), 4115.0
[INSERT], 99thPercentileLatency(us), 7571.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 165349.0
[OVERALL], Throughput(ops/sec), 604.781401762333
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 161.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09736980568373561
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 161.0
[TOTAL_GC_TIME_%], Time(%), 0.09736980568373561
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10556.0
[CLEANUP], MinLatency(us), 10552.0
[CLEANUP], MaxLatency(us), 10559.0
[CLEANUP], 95thPercentileLatency(us), 10559.0
[CLEANUP], 99thPercentileLatency(us), 10559.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1638.42195
[INSERT], MinLatency(us), 496.0
[INSERT], MaxLatency(us), 579583.0
[INSERT], 95thPercentileLatency(us), 4111.0
[INSERT], 99thPercentileLatency(us), 7087.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 164118.0
[OVERALL], Throughput(ops/sec), 609.3176860551555
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 142.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08652311141983207
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 142.0
[TOTAL_GC_TIME_%], Time(%), 0.08652311141983207
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11140.0
[CLEANUP], MinLatency(us), 11136.0
[CLEANUP], MaxLatency(us), 11143.0
[CLEANUP], 95thPercentileLatency(us), 11143.0
[CLEANUP], 99thPercentileLatency(us), 11143.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1625.64134
[INSERT], MinLatency(us), 537.0
[INSERT], MaxLatency(us), 214655.0
[INSERT], 95thPercentileLatency(us), 4095.0
[INSERT], 99thPercentileLatency(us), 7607.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 171365.0
[OVERALL], Throughput(ops/sec), 583.5497330259972
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 143.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.0834476118227176
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 143.0
[TOTAL_GC_TIME_%], Time(%), 0.0834476118227176
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10180.0
[CLEANUP], MinLatency(us), 10176.0
[CLEANUP], MaxLatency(us), 10183.0
[CLEANUP], 95thPercentileLatency(us), 10183.0
[CLEANUP], 99thPercentileLatency(us), 10183.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1699.18615
[INSERT], MinLatency(us), 534.0
[INSERT], MaxLatency(us), 540671.0
[INSERT], 95thPercentileLatency(us), 4171.0
[INSERT], 99thPercentileLatency(us), 7939.0
[INSERT], Return=OK, 100000
```
### Cluster size: 8 masters

```
NAME            STATUS    AGE
172.17.13.24    Ready     12h
172.17.13.240   Ready     5h
172.17.13.241   Ready     4h
172.17.13.242   Ready     3h
172.17.13.243   Ready     1h
172.17.13.246   Ready     2h
172.17.13.247   Ready     1h
172.17.13.249   Ready     3h
```


#### Mongopod test on c1m1

```
ubuntu@ycsb-2:~/YCSB$ mongo -host 172.17.13.247:27017
MongoDB shell version: 3.2.6
connecting to: 172.17.13.247:27017/test
Server has startup warnings:
2016-05-06T11:37:12.219+0000 I CONTROL  [initandlisten]
2016-05-06T11:37:12.226+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-06T11:37:12.226+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-06T11:37:12.227+0000 I CONTROL  [initandlisten]
2016-05-06T11:37:12.227+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-06T11:37:12.228+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-06T11:37:12.228+0000 I CONTROL  [initandlisten]
> show dbs
local  0.000GB
ycsb   0.109GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb -load
Loading workload...
Starting test.
May 06, 2016 11:52:58 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[172.17.13.247:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://172.17.13.247:27017/yscb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 06, 2016 11:52:58 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=172.17.13.247:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 06, 2016 11:53:02 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:4}] to 172.17.13.247:27017
May 06, 2016 11:53:02 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=172.17.13.247:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=598142193}
May 06, 2016 11:53:05 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017
May 06, 2016 11:59:34 AM com.mongodb.diagnostics.logging.JULLogger log
WARNING: Got socket exception on connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017. All connections to 172.17.13.247:27017 will be closed.
May 06, 2016 11:59:34 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017 because there was a socket exception raised on another connection from this pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 396316.0
[OVERALL], Throughput(ops/sec), 104.85067471411702
[TOTAL_GCS_PS_Scavenge], Count, 16.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 101.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.025484714217947294
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 16.0
[TOTAL_GC_TIME], Time(ms), 101.0
[TOTAL_GC_TIME_%], Time(%), 0.025484714217947294
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2573.0
[CLEANUP], MinLatency(us), 2572.0
[CLEANUP], MaxLatency(us), 2573.0
[CLEANUP], 95thPercentileLatency(us), 2573.0
[CLEANUP], 99thPercentileLatency(us), 2573.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 45360.0
[INSERT-FAILED], MinLatency(us), 45344.0
[INSERT-FAILED], MaxLatency(us), 45375.0
[INSERT-FAILED], 95thPercentileLatency(us), 45375.0
[INSERT-FAILED], 99thPercentileLatency(us), 45375.0
[INSERT], Operations, 41554.0
[INSERT], AverageLatency(us), 9510.066708379458
[INSERT], MinLatency(us), 706.0
[INSERT], MaxLatency(us), 1.7711103E7
[INSERT], 95thPercentileLatency(us), 4787.0
[INSERT], 99thPercentileLatency(us), 48895.0
[INSERT], Return=OK, 41554
[INSERT], Return=ERROR, 1
```

### Reference frame


Native mongodb test:
```
[OVERALL], RunTime(ms), 109258.0
[OVERALL], Throughput(ops/sec), 915.2647861026195
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 131.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.11989968697944314
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 131.0
[TOTAL_GC_TIME_%], Time(%), 0.11989968697944314
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9076.0
[CLEANUP], MinLatency(us), 9072.0
[CLEANUP], MaxLatency(us), 9079.0
[CLEANUP], 95thPercentileLatency(us), 9079.0
[CLEANUP], 99thPercentileLatency(us), 9079.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1079.1023
[INSERT], MinLatency(us), 438.0
[INSERT], MaxLatency(us), 288255.0
[INSERT], 95thPercentileLatency(us), 1624.0
[INSERT], 99thPercentileLatency(us), 3367.0
[INSERT], Return=OK, 100000
``` 

