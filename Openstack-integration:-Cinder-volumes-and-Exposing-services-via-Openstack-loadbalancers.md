## Manually creating a cinder volume

Attaching a volume to an openstack instance via the dashboard is easy and self-explaining.
In Linux this volume is available as a device under /dev/sdb for example.

To make the volume available for kubernetes, it is recommended to create a filesystem on it, mount it once and then unmount it again
 
First you have to create a disk partition for this device using fdisk:
`fdisk /dev/sdb`
Then you get a menu where you can add a partition and then write the partition to the disk. The name of the partition is sdb1 (partition 1 on disk b).

Second you make a filesystem on the disk using mkfs: `mkfs.ext4 /dev/sdb1`

Finally you mount the filesystem as a subdirectory in the root filesystem: 
```
mkdir /my/own/datadir
mount -t ext4 /dev/sdb1 /my/own/datadir
```
As file system type typically ext4 is choosen, hence the ext4 extensions of mkfs and the -t option in mount

You can then reference the created directory in Kubernetes pods using an hostPath volume

## Using the Cinder plugin of Kubernetes

The disadvantage of using a hostPath volume is that when the Pod is created on another node the hostPath volume cannot be migrated to the another node. It is therefore better to link the Pods with a **cinder** volume or a **flocker** volume.

### Integrating Kubernetes with Openstack
First of all, you have to use the kube-deploy/docker-multinode release:
```
git clone https://github.com/kubernetes/eddytruyen/kube-deploy/
```

Second you need to start the master and worker with 2 options `cloud-provider=openstack` and `cloud-config=`file that is located inside a mounted host path`.

The cloud-config file can be found in [here](https://github.com/eddytruyen/containers_on_openstack/tree/master/openstack-integration/) and is copied here:

```
[Global]
auth-url=https://dnetcloud.cs.kuleuven.be:35357/v3
username=eddy
region=RegionOne
password=
tenant-name=eddy
#tenant-id=139894a942a04bc2bfb6591beeb349f6
domain-name=default
#domain-id=default
#api-key=3
#image-api-version=2
[LoadBalancer]
create-monitor=yes
subnet-id=e47286b9-e7d1-45e9-a7ba-d1d406125e7c
#floating-network-id=90e26eb8-f2ad-4b50-bbdf-b31380a69d49
manage-security-groups=no
[BlockStorage]
trust-device-path=yes
```
The above cloud config configures Kubernetes where to find the Cinder volume service and the Openstack LBaaS service

#### Modifying the hyperkube image
First you need to create a custom hyperkube image in order to start up the necessary kubernetes components with the  cloud_config file:

Steps to do that:

* First build the appropriate version of the kubernetes project
```
git clone https://github.com/kubernetes/kubernetes
cd kubernetes
git checkout v1.1.7 
build/run.sh hack/build-go
```
The last command actually runs the entire build process in a Docker container.

* Then edit 2 files in directory kubernetes/cluster/images/hyperkube.

Edit the Makefile to ensure that the VERSION variable is set to v1.4.8 and that a Docker image is being build and pushed for your own Docker repository (other than the original hyperkube's repository).  Also edit the Dockerfile to ensure that your cloud_config file is copied into the Dockerfile. 

Examples of the modified Makefile and Docker file can be found [here](../../tree/master/openstack-integration/building-customized-hyperkube)

* Run make
Depending on the version of Kubernetes run `make` or `make push`


#### Attaching cloud-config file via a volume mount to the hyperkube image

Simply link the volume to the hyperkube container by modifying the master and worker startup scripts in docker-multinode/common.sh:

```
docker run \
        [..]
        -v /home/ubuntu/containers_on_openstack/openstack-integration/hyperkube:/openstack
        /hyperkube:v${K8S_VERSION} \
        /hyperkube kubelet \
            [..]
            --cloud-provider=openstack
            --cloud-config=/openstack/cloud_config
            --v=2
```

# Trying it out with an example

See kube-yaml-files-of-services/kube-mongo in code repository.
A cinder volume is referenced in the pv.yaml file. The persistent volume is bound to an application via a claim.
A mongodb pod mounts its data/db dir to the claimed directory.

# Exposing a Kubernetes service via an openstack loadbalancer
The above cloud-config also configures kubernetes to use the LBaas openstack service. 
For example deploy a cassandra service of type loadbalancer: https://github.com/eddytruyen/containers_on_openstack/tree/master/kube-yaml-files-of-services/cassandra/experiment-2


