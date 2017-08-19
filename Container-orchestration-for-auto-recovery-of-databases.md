This wiki page provides code and results of the experiments for our paper, entitled "Evaluation of container orchestration systems with respect to auto-recovery of databases"

All configurations for the MongoDB deployments, YCSB benchmark, and the results of the experiments can be found in [this subdirectory of the project](../tree/master/Middleware2017). It is structured according to the two experiments. Within each experiment directory, there is a subdirectory containing the scripts or declarative configurations for starting the Mongodb instances, respectively by means of Docker, Kubernetes, Docker Swarm, and apt-get and upstart. Additional bar plots and scaleplots are provided in the Rdata-results subdirectory of each experiment. Resource measurements stats and some analysis can be found in de dstat-analysis subdirectory of each experiment.

More specifically, additional information for experiment 1: 
* A detailed analysis of the reported resource consumption for Workload E in Table 2 of the paper can be found in the in [this excell sheet](../tree/master/Middleware2017/experiment1/research_question_1/results/dstat-analysis/Comparison_Ev1.xlsx )
* An overview of the mean and 0.95 quantile response latencies for all workloads of research questions 1 and 2 can be found
[here](../tree/master/Middleware2017/experiment1/research_question_1/results/Rdata-results) and [here](../tree/master/Middleware2017/experiment1/research_question_2/results/Rdata-results) 
* All Rdata is stored in rds files.

Information about the used deployment tools for setting up container orchestration systems can be found below:

* [Portable multi-node Kubernetes-cluster using docker-multinode](https://github.com/eddytruyen/kube-deploy/tree/master/docker-multinode)
  * [Explanation of the install scripts](Deploying-a-kubernetes-cluster-based-on-the-docker-multi-node-project)
  
* [Installing docker swarm integrated mode](Docker-swarm-integrated-mode)
  
* Integration with Flocker (deprecated)
   * [Docker Swarm](https://flocker.readthedocs.io/en/latest/docker-integration/manual-install.html)
   * [Kubernetes](https://github.com/eddytruyen/kube-deploy/wiki/Flocker-volumes-for-the-Portable-Multi-Node-Kubernetes-cluster-(deprecated))
   * scripts for starting and managing a running Flocker deployment can be found in [this subdirectory](../tree/master/flocker)

* [Installing kubeadm](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/)

* [Installing MongoDB replicasets in Ubuntu VMs](Installing-MongoDB-replicasets-in-Ubuntu)

* [Tutorial: deploying all the above CO systems on our OpenStack cloud, and deploying MongoDB clusters](https://github.com/eddytruyen/containers_on_openstack/wiki/Tutorial:-Container-orchestration-on-Our-OpenStack-cloud:-A-MongoDB-case-study)


Some of the above links contain deprecated information. The container orchestration systems and their surrounding eco-system of deployment tools and plugins evolve after all quicker than we are able to evaluate it! 
 
For example, docker-multinode has been superseeded by kubeadm in the official kubernetes.io documentation site. It has heen discontinued and removed from github. 

Moreover, the company behind the Open source software Flocker (https://github.com/ScatterHQ/flocker/) has stopped. As such all Linux packages and latest resources where destroyed on AWS.  We migitated this issue by creating images of the VMs with Flocker installed on it. As such we could continue the experiments. 

Flocker has been a pioneer in data volume management for dockerized applications. Testing Flocker and the older docker-multinode project still has a lot of value as it provides us with insights about their actual performance and what could be learned to improve the performance.
