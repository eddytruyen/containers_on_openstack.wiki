This wiki page provides code and results of the experiments for our paper, entitled "Performance overhead of container orchestration framework for multi-tenant database deployments"

An [extended version](../tree/master/SAC2019-Cloud_Computing/extended-paper.pdf) is also available.

All configurations for the MongoDB and Cassandra deployments and the raw and analyzed results of the experiments can be found in [this subdirectory of the project](../tree/master/SAC2019-Cloud_Computing). There is a `cassandra` sub-directory within which there is a subdirectory `deployment-code` containing the scripts or declarative configurations for starting the database instances, respectively by means of Docker, Kubernetes, Docker Swarm, and apt-get and upstart. Secondly, the experimental findings are stored in the `results` sub-directory. In this sub-directory separate subdirectories are created for storing: (i) the raw YCSB benchmark data,  (ii) the statistical R analysis of this data and all scalability graphs that have been computed using the statistical software program R., (iii) dstat data and its R analysis for Cassandra. Readme files are added in each sub-directory for getting started.
Note that the data in these sub-directories contains data of more variant Cassandra deployments and the YCSB workloads A, B, C, D and F. The SAC 2019 short paper only analyzes the LOAD phase of the YCSB workload A however. 

In the right sidebar of this wiki, you find information that helps  to reproduce our experiments. 
