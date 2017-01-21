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
First of all, you need to start the hyperkube container with 2 options `cloud-provider=openstack` and `cloud-config=`file that is located inside the hyperkube container image or on a mounted host path`.

The cloud_config file can be found in [here](https://github.com/eddytruyen/containers_on_openstack/tree/master/openstack-integration/hyperkube)


#### Attaching cloud_config file via a volume mount to the hyperkube image

Simply link the volume to the hyperkube container:

```
docker run \
        --net=host \
        --pid=host \
        --privileged \
        --restart=on-failure \
        -d \
        -v /sys:/sys:ro \
        -v /var/run:/var/run:rw  \
        -v /:/rootfs:ro \
        -v /var/lib/docker/:/var/lib/docker:rw \
        -v /var/lib/kubelet/:/var/lib/kubelet:rw \
        **-v /home/ubuntu/containers_on_openstack/openstack-integration/hyperkube:/openstack \**
        /hyperkube:v${K8S_VERSION} \
        /hyperkube kubelet \
            --allow-privileged=true \
            --api-servers=http://${MASTER_IP}:8080 \
            --address=0.0.0.0 \
            --enable-server \
            --cluster-dns=10.0.0.10 \
            --cluster-domain=cluster.local \
            --containerized \
            **--cloud-provider=openstack \**
            **--cloud-config=/openstack/cloud_config \**
            --v=2
```

Run Kubernetes with the modified master and worker scripts

See `master.sh` and `worker.sh` [here](https://github.com/eddytruyen/containers_on_openstack/tree/master/openstack-integration/hyperkube) Copy these 2 files to the `~/kube-deploy/docker-multinode/` directory.

See kube-yaml-files-of-services/kube-mongo in code repository.
A cinder volume is referenced in the pv.yaml file. The persistent volume is bound to an application via a claim.
A mongodb pod mounts its data/db dir to the claimed directory.

## Other volume managers:

I successfully used [Flocker](../wiki/Installing-Flocker-for-automated-volume-migration) for integrating Cinder and Kubernetes

