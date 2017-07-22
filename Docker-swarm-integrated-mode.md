Docker swarm is integrated in docker engine since version 1.12

To install docker-engine on ubuntu using this project execute the following script:

```
apt-get update
apt-get install -y git
git clone https://github.com/eddytruyen/containers_on_openstack
cd containers_on_openstack/docker_1.12
./dockerinstall
```

To start a swarm manager execute `docker swarm init`

This command outputs a command for joining other nodes as worker nodes using the `docker swarm join` operation

That's it.

