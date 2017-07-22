I started kube-adm with cloud-provider=openstack
cloud-config is  below 

```
[Global]
auth-url=
username=eddy
region=RegionOne
password=
tenant-name=eddy
domain-name=default
[LoadBalancer]
create-monitor=no
subnet-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38
manage-security-groups=no
[BlockStorage]
trust-device-path=yes
```

kubeadm.conf extended with cloud-config and cloud-provider options:
```
root@kube-adm-master:/etc/systemd/system/kubelet.service.d# more 10-kubeadm.conf
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--kubeconfig=/etc/kubernetes/kubelet.conf -
-require-kubeconfig=true"
Environment="KUBELET_SYSTEM_PODS_ARGS=--pod-manifest-path=/etc/kubernetes/manife
sts --allow-privileged=true --cloud-provider=openstack --cloud-config=/etc/kuber
netes/cloud-config"
...
```
Starting master with flannel
```
$kubeadm init --cloud-provider=openstack --pod-network-cidr 10.244.0.0/16
[kubeadm] WARNING: kubeadm is in alpha, please do not use it for production clusters.
[preflight] Running pre-flight checks
[preflight] Starting the kubelet service
[init] Using Kubernetes version: v1.5.4
WARNING: For cloudprovider integrations to work --cloud-provider must be set for all kubelets in the cluster.
        (/etc/systemd/system/kubelet.service.d/10-kubeadm.conf should be edited for this purpose)
[tokens] Generated token: "f4922b.87418e9c565b6254"
[certificates] Generated Certificate Authority key and certificate.
[certificates] Generated API Server key and certificate
[certificates] Generated Service Account signing keys
[certificates] Created keys and certificates in "/etc/kubernetes/pki"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/kubelet.conf"
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/admin.conf"
[apiclient] Created API client, waiting for the control plane to become ready
[apiclient] All control plane components are healthy after 214.524360 seconds
[apiclient] Waiting for at least one node to register and become ready
[apiclient] First node is ready after 30.007497 seconds
[apiclient] Creating a test deployment
[apiclient] Test deployment succeeded
[token-discovery] Created the kube-discovery deployment, waiting for it to become ready
[token-discovery] kube-discovery is ready after 2.006362 seconds
[addons] Created essential addon: kube-proxy
[addons] Created essential addon: kube-dns

Your Kubernetes master has initialized successfully!

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
    http://kubernetes.io/docs/admin/addons/

You can now join any number of machines by running the following on each node:

kubeadm join --token=f4922b.87418e9c565b6254 172.17.13.144

$kubectl apply -f flannel.yml
serviceaccount "flannel" created
configmap "kube-flannel-cfg" created
daemonset "kube-flannel-ds" created
```

Then on kube-adm-worker node (also with cloud-config file and modified 10-kubeadm.conf file):
```
$kubeadm join --token=f4922b.87418e9c565b6254 172.17.13.144
[kubeadm] WARNING: kubeadm is in alpha, please do not use it for production clusters.
[preflight] Running pre-flight checks
[preflight] Starting the kubelet service
[tokens] Validating provided token
[discovery] Created cluster info discovery client, requesting info from "http://172.17.13.144:9898/cluster-info/v1/?token-id=f4922b"
[discovery] Cluster info object received, verifying signature using given token
[discovery] Cluster info signature and contents are valid, will use API endpoints [https://172.17.13.144:6443]
[bootstrap] Trying to connect to endpoint https://172.17.13.144:6443
[bootstrap] Detected server version: v1.5.4
[bootstrap] Successfully established connection with endpoint "https://172.17.13.144:6443"
[csr] Created API client to obtain unique certificate for this node, generating keys and certificate signing request
[csr] Received signed certificate from the API server:
Issuer: CN=kubernetes | Subject: CN=system:node:kube-adm-worker | CA: false
Not before: 2017-03-08 12:41:00 +0000 UTC Not After: 2018-03-08 12:41:00 +0000 UTC
[csr] Generating kubelet configuration
[kubeconfig] Wrote KubeConfig file to disk: "/etc/kubernetes/kubelet.conf"

Node join complete:
* Certificate signing request sent to master and response
  received.
* Kubelet informed of new secure connection details.

Run 'kubectl get nodes' on the master to see this machine join.
```
All configuration files are at https://github.com/eddytruyen/containers_on_openstack/tree/master/kubeadm

##Results

### YCSB Workloada via loadbalancer

```
ubuntu@yscb-3:~/YCSB-eddy/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.147:27017/ycsb
[OVERALL], RunTime(ms), 136272.0
[OVERALL], Throughput(ops/sec), 733.8264647176236
[TOTAL_GCS_PS_Scavenge], Count, 40.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 112.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08218856404837384
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 40.0
[TOTAL_GC_TIME], Time(ms), 112.0
[TOTAL_GC_TIME_%], Time(%), 0.08218856404837384
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10076.0
[CLEANUP], MinLatency(us), 10072.0
[CLEANUP], MaxLatency(us), 10079.0
[CLEANUP], 95thPercentileLatency(us), 10079.0
[CLEANUP], 99thPercentileLatency(us), 10079.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1251.90297
[INSERT], MinLatency(us), 506.0
[INSERT], MaxLatency(us), 147199.0
[INSERT], 95thPercentileLatency(us), 1717.0
[INSERT], 99thPercentileLatency(us), 3127.0
[INSERT], Return=OK, 100000
```

### YCSB workloada via nodeport at most nearest kubernetes cluster node, which is also the master node

```
ubuntu@yscb-3:~/YCSB-eddy/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.144:30728/ycsb
INFO: Closed connection [connectionId{localValue:2, serverValue:7}] to 172.17.13.144:30728 because the pool has been closed.
[OVERALL], RunTime(ms), 77439.0
[OVERALL], Throughput(ops/sec), 1291.3389893981068
[TOTAL_GCS_PS_Scavenge], Count, 40.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 77.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09943310218365423
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 40.0
[TOTAL_GC_TIME], Time(ms), 77.0
[TOTAL_GC_TIME_%], Time(%), 0.09943310218365423
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3803.0
[CLEANUP], MinLatency(us), 3802.0
[CLEANUP], MaxLatency(us), 3803.0
[CLEANUP], 95thPercentileLatency(us), 3803.0
[CLEANUP], 99thPercentileLatency(us), 3803.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 666.56789
[INSERT], MinLatency(us), 407.0
[INSERT], MaxLatency(us), 99391.0
[INSERT], 95thPercentileLatency(us), 922.0
[INSERT], 99thPercentileLatency(us), 1444.0
[INSERT], Return=OK, 100000
```