# Install Kubernetes master node on ubuntu xenial

To install kubernetes master node execute the following script using this project

```
apt-get update
git clone https://github.com/eddytruyen/containers_on_openstack
cd kubeadm
sudo su
./step1.sh
kubeadm init
exit
./step2.sh
```
`kubeadm` init outputs the following:
```
[...]
Your Kubernetes master has initialized successfully!

[....]

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  http://kubernetes.io/docs/admin/addons/

You can now join any number of machines by running the following on each node
as root:

  kubeadm join --token <token> <master-ip>:<master-port> --discovery-token-ca-cert-hash sha256:<hash>
```
Copy the kubeadm join command into an empty text file. Then exit root, and execute the `step2.sh` script to 
copy credentials to access the kubernetes to your HOME directory

Next you need to install the weave plugin

```
sudo sysctl net.bridge.bridge-nf-call-iptables=1
export kubever=$(kubectl version | base64 | tr -d '\n')
kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$kubever"
```
Wait until the kubernetes master node is ready by executing `kubectl get nodes`.

# Install Kubernetes worker node on another ubuntu xenial VM

```
apt-get update
git clone https://github.com/eddytruyen/containers_on_openstack
cd kubeadm
sudo su
./step1.sh
```

Execute then the join command that you copied into the text file and reboot:

```
kubeadm join --token <token> <master-ip>:<master-port> --discovery-token-ca-cert-hash sha256:<hash>
reboot
```

# For deployments with HostPorts Install the portmap CNI plugin
In order to setup database deployments with hostports you need to install the portmap CNI plugin on each master and worker node:
```
cd weave
./install-hostmapper.sh
```
On a node with working kubectl (e.g. the master), run:

```
kubectl delete po --all --namespace=kube-system
```





