This wiki page provides code and results of the experiments for our paper, entitled "Evaluation of container orchestration systems with respect to auto-recovery of databases"

All configurations for the MongoDB deployments, YCSB benchmark, and the results of the experiments can be found [this subdirectory of the project](../tree/master/Middleware2017). It is structured according to the two experiments. Within each experiment directory, there is a subdirectory containing the scripts or declarative configurations for starting the Mongodb instances by means apt-get and upstart,  Docker, Kubernetes, and Docker Swarm .

Information about the used deployment tools for setting up container orchestration systems can be found below:

* [Portable multi-node Kubernetes-cluster using docker-multinode](https://github.com/eddytruyen/kube-deploy/tree/master/docker-multinode)
  * [Explanation of the install scripts](../../wiki/Deploying-a-kubernetes-cluster-based-on-the-docker-multi-node-project)
  * [Integration with openstack Cinder and LBaaS services](../../wiki/Openstack-integration:-Cinder-volumes-and-Exposing-services-via-Openstack-loadbalancers-(tested-until-kubernetes-version-1.1.7))
  
* [Installing docker swarm integrated mode](../../wiki/Docker-swarm-integrated-mode)
  
* Integration with Flocker (deprecated)
   * [Docker Swarm] (https://flocker.readthedocs.io/en/latest/docker-integration/manual-install.html)
   * [Kubernetes] (https://github.com/eddytruyen/kube-deploy/wiki/Flocker-volumes-for-the-Portable-Multi-Node-Kubernetes-cluster-(deprecated))
   * scripts for starting and managing a running Flocker deployment can be found in [this subdirectory](../tree/Master/flocker)

* [Installing kubeadm](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/)

 