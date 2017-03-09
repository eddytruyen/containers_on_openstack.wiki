
single mongodb without flocker
```
ubuntu@docker-swarm-manager:~$ docker node ls
ID                           HOSTNAME                       STATUS  AVAILABILITY  MANAGER STATUS
9p3vbn3uhkxyvjqk63nnysu0v    docker-swarm-worker            Ready   Active
c13ergh5b6ou9ox9uwptarsj7 *  docker-swarm-manager           Ready   Active        Leader
hvq27tzchngc79gtflcq3hj80    docker-swarm-worker-near-ycsb  Ready   Active


root@docker-swarm-worker:/# docker volume create -d local --name=mongodb
mongodb

docker service create --network flannel --constraint node.hostname==docker-swarm-worker --mount target=/data/db,source=mongodb,type=volume,volume-driver=local -p 27017 mongo:3.2.12 --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```

docker service create --mount type=volume,src=mongo-1,dst=/data/db,volume-driver=flocker --name mongo-1 --replicas=1 mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0