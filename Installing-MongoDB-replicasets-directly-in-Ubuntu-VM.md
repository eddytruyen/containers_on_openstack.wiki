Launch three openstack Ubuntu 16.04 instances with names `mongodb-1`, `mongodb-2`, `mongodb-3`

### On every node

say, `mongodb-1`, execute the following commands

```
sudo apt-get update 
git clone https://github.com/eddytruyen/containers_on_openstack
containers_on_openstack/IEEECloud2018/mongodb/deployment-code/VM_/mongodb-install
```
Note that the `mongodb-install` script installs mongodb version 3.2.12. Mongodb:3.2.4 is unfortunately not available in the 
package repository of ubuntu-xenial. To circumvent this problem, we installed mongodb:3.2.4 binary directly from [packages.ubuntu.com](https://packages.ubuntu.com/xenial/juju-mongodb3.2) and installed it under /usr/bin or /usr/local/bin. To start the mongodb instance in a replicaset execute the [start_mongod_rs.sh script](../blob/IEEECloud2018/mongodb/deployment-code/VM_/IEEECloud2018/mongodb/deployment-code/VM_/start_mongod_rs.sh). 




 


Then modify /etc/hosts as follows:

```
127.0.0.1 localhost mongodb-1
<ip-address of mongodb-1> mongodb-1
<ip-address of mongodb-2> mongodb-2
<ip-address of mongodb-3> mongodb-3
```

Then modify /etc/hostname as follows

```
mongodb-1
```

Then logout en login to read the /etc/hosts file.

Then modify the configuration file of mongodb `/etc/mongodb.conf` with the following options set or changed:

```
net.bindIp: 0.0.0.0 
processManagement.fork: true
replication.replSetName: rs0
```

Finally execute the following commands

```
sudo service mongod stop
sudo rm -r /var/lib/mongodb/*
sudo service mongod start
```



### On primary node
Setup the MongoDB replicaset by running the following [command](../blob/master/IEEECloud2018/mongodb/deployment-code/VM_/rs-initiate-command)
:

```
rs.initiate({
     "_id" : "rs0",
     "version" : 1,
     "members" : [
          {
               "_id" : 0,
               "host" : "mongodb-1",
               "priority" : 1,
	       "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1
          },
          {
               "_id" : 1,
               "host" : "mongodb-2",
               "priority" : 1,
               "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1

          },
          {
               "_id" : 2,
               "host" : "mongodb-3",
               "priority" : 1,
               "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1
          }
     ],
     "settings" : {
              "chainingAllowed" : true,
              "heartbeatIntervalMillis" : 2000,
              "heartbeatTimeoutSecs" : 10,
              "electionTimeoutMillis" : 10000
        }

});
```


```
ubuntu@mongodb-1:~$ mongo
MongoDB shell version: 3.2.4
connecting to: test
Server has startup warnings:
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten]
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten]
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-25T20:11:24.865+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> rs.initiate(....)
```

Check the status:

``` 
rs0:PRIMARY> rs.status()
{
        "set" : "rs0",
        "date" : ISODate("2016-04-25T20:19:11.336Z"),
        "myState" : 1,
        "term" : NumberLong(1),
        "heartbeatIntervalMillis" : NumberLong(2000),
        "members" : [
                {
                        "_id" : 0,
                        "name" : "mongodb-1:27017",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 467,
                        "optime" : {
                                "ts" : Timestamp(1461615534, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDate" : ISODate("2016-04-25T20:18:54Z"),
                        "electionTime" : Timestamp(1461615094, 2),
                        "electionDate" : ISODate("2016-04-25T20:11:34Z"),
                        "configVersion" : 3,
                        "self" : true
                },
                {
                        "_id" : 1,
                        "name" : "mongodb-2:27017",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 20,
                        "optime" : {
                                "ts" : Timestamp(1461615534, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDate" : ISODate("2016-04-25T20:18:54Z"),
                        "lastHeartbeat" : ISODate("2016-04-25T20:19:10.866Z"),
                        "lastHeartbeatRecv" : ISODate("2016-04-25T20:19:09.871Z"),
                        "pingMs" : NumberLong(1),
                        "syncingTo" : "mongodb-1:27017",
                        "configVersion" : 3
                },
                {
                        "_id" : 2,
                        "name" : "mongodb-3:27017",
                        "health" : 1,
                        "state" : 5,
                        "stateStr" : "STARTUP2",
                        "uptime" : 16,
                        "optime" : {
                                "ts" : Timestamp(0, 0),
                                "t" : NumberLong(-1)
                        },
                        "optimeDate" : ISODate("1970-01-01T00:00:00Z"),
                        "lastHeartbeat" : ISODate("2016-04-25T20:19:10.868Z"),
                        "lastHeartbeatRecv" : ISODate("2016-04-25T20:19:09.936Z"),
                        "pingMs" : NumberLong(1),
                        "syncingTo" : "mongodb-2:27017",
                        "configVersion" : 3
                }
        ],
        "ok" : 1
}
```