This wiki page provides code and results of the experiments for our paper, entitled "Evaluation of container orchestration systems for deployment and management of NoSQL database clusters"

* [Published Paper](../tree/master/SAC2019-Cloud_Computing/paper.pdf)
* [Presented poster](../tree/master/SAC2019-Cloud_Computing/poster.pdf)
* [Poster with detailed MongoDB graphs](../tree/master/SAC2019-Cloud_Computing/poster_MongoDBdetails.pdf)

All configurations for the MongoDB and Cassandra deployments and the raw and analyzed results of the experiments can be found in [this subdirectory of the project](../tree/master/IEEECloud2018). It is structured according to the databases that have been used as case study. Within each database, there is a subdirectory `deployment-code` containing the scripts or declarative configurations for starting the database instances, respectively by means of Docker, Kubernetes, Docker Swarm, and apt-get and upstart. Secondly, separate subdirectories are created for the different research questions (RQs) of the paper. Each RQ directory contains in separate subdirectories: (i) the raw YCSB benchmark data,  (ii) the statistical R analysis of this data and all scalability graphs that have been computed using the statistical software program R., (iii) dstat data and its R analysis for Cassandra.

In the right bar of this wiki, you find information that helps  to reproduce our experiments. 
For cassandra detailed scripts and readme files are added in the `deployment-code` subdirectory for DockerOnly, Kubernetes and Docker Swarm


