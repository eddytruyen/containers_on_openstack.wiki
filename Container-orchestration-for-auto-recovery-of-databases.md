This wiki page provides code and results of the experiments for our paper, entitled "Evaluation of container orchestration systems with respect to auto-recovery of databases"

All configurations for the MongoDB deployments, YCSB benchmark, and the results of the experiments can be found in [this subdirectory of the project](../tree/master/Middleware2017). It is structured according to the two experiments. Within each experiment directory, there is a subdirectory containing the scripts or declarative configurations for starting the Mongodb instances by means apt-get and upstart,  Docker, Kubernetes, and Docker Swarm. Additional bar plots and scaleplots are provided in the Rdata-results subdirectory.

Additional information for experiment 1: 
* A detailed analysis of the reported resource consumption for Workload E in Table 2 of the paper can be found in the excelsheet Comparison_Ev1.xlsx in [this subdirectory](.../tree/master/Middleware2017/experiment1/research_question_1/results/dstat-analysis/)
* An overview of the mean and 0.95 quantile response latencies for all workloads of research question 1 and q can be found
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