## Installation of the Flocker cluster
I followed instructions from https://docs.clusterhq.com/en/latest/kubernetes-integration/manual-install.html

There was some ambiguity in the Section [Configuring cluster authentication](https://docs.clusterhq.com/en/latest/kubernetes-integration/configuring-authentication.html).
It is the idea that you generate node certificates for each openstack instance to which volumes should be attached. You have to generate these node certificates from the openstack instance where the flockercli package is installed (typically the control service node of Flocker), and in the directory where the cluster.crt certificate is stored. Then scp a pair of certificate and private key to each openstack instance under directory /etc/flocker and rename these files to node.crt and node.key. Also scp the cluster.crt file to each openstack instance under the same directory.   

## Integration with Cinder
Next you have to create on each openstack instane an [`agent.yml`](../../tree/master/flocker/agent.yml) file in the /etc/flocker/ directory to let Flocker talk to Cinder.

## Installing Flocker client

Install the flockerctl command at the control-service node. https://docs.clusterhq.com/en/latest/flocker-features/flockerctl.html

To run flockerctl, you need an APIUser certificate. How to create one is specified here:https://docs.clusterhq.com/en/latest/kubernetes-integration/generate-api-certificates.html. You also need to set 3 environment variables:

```
export FLOCKER_CERTS_PATH=/etc/flocker
export FLOCKER_USER=kubernetes
export FLOCKER_CONTROL_SERVICE=172.17.13.43
```

## Bug 

There is a bug in version 1.13:

See: https://github.com/ClusterHQ/flocker/issues/2841

Quick fix: update file `cinder.py` in directory `/opt/flocker/lib/python2.7/site-packages/flocker/node/agents/` with new file in code repository `flocker/cinder.py`.

This bug has been resolved in version 1.14

## Integrating Kubernetes and Flocker

I used the docker-multinode project at kubernetes/kube-deploy to create a portable multi-node Kubernetes cluster
I created a [small fork](https://github.com/eddytruyen/kube-deploy/tree/master/docker-multinode) of this project to integrate Kubernetes with Flocker. This modification entails that the necessary environment variables and security credentials for accessing Flocker are passed to the hyperkube containers of Kubernetes. 

## Final Tips

You have to specify a name when creating a dataset. Otherwise the kubernetes agent will not be able to find the dataset.

To create a dataset with a name you have to specify the following command

```
flockerctl create -m name=my-volume -s 50G -n 265a0498
```

Flocker will then complain to Kubernetes that it can't find the dataset by its datasetID, but this warning is skipped by Kubernetes. Next the Pod will start its containers and the volume is linked with a subdirectory of `/flocker` directory.