## General

1) Cassandra docker uses openjdk vm while cassandra recommends installing oracle jvm.
This is not a problem when only running cassandra. Only when developing and building cassandra, the Oracle jdk is needed

## Cassandra native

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