# Kubernetes

Follow [the official documentation](https://kubernetes.io/docs/setup/independent/install-kubeadm/) to install kubeadm

This blog is also very useful:

- https://blog.alexellis.io/kubernetes-in-10-minutes/
- https://www.youtube.com/watch?v=6xJwQgDnMFE

Stop nginx if running: `sudo systemctl stop nginx`

List actively used ports: `netstat -ntlp | grep LISTEN`

Disable swap:
```bash
cat /proc/swaps
swapoff
```

Close firewall: https://askubuntu.com/questions/724792/how-to-make-sure-that-firewall-is-off

## TODO

Managing tokens and automating kubeadm: https://kubernetes.io/docs/admin/kubeadm/#manage-tokens

### After installing docker, kubectl, kubeadm, kubelet
```bash
systemctl daemon-reload
systemctl restart docker
systemctl restart kubelet

kubectl version  # git v1.8.3
kubeadm version  # git v1.8.3
kubelet --version version  # Kubernetes v1.8.3

ls -alh /etc/kubernetes
ls -alh /etc/kubernetes/manifests/  # conf files
ls -alh /etc/kubernetes/pki  # certs

sudo ls -alh /var/lib/docker/containers
```

### Notes on initilazing kubernetes
```bash
kubeadm init --pod-network-cidr=10.244.0.0/16  # for flannel network
kubeadm init --pod-network-cidr=192.168.0.0/16  # for calico network
[kubeadm] WARNING: kubeadm is in beta, please do not use it for production clusters.
[kubeadm] WARNING: starting in 1.8, tokens expire after 24 hours by default (if you require a non-expiring token use --token-ttl 0)

# this command is used when a worker node is joining master
kubeadm join --token 325763.42c8b671ace68a0e 172.31.28.111:6443 --discovery-token-ca-cert-hash sha256:1939a104914e453284347981a9642b6d87497df1e9b771ca17da80fbabb125ee

kubectl get pods --namespace=kube-system
kubectl get nodes
```

### Important while installing flannel
Run both of this:
```bash
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/k8s-manifests/kube-flannel-rbac.yml
```

### Useful commands
```bash
kubectl get all --all-namespaces
kubectl get services --all-namespaces
kubectl get deployment --all-namespaces

cat /home/ubuntu/.kube/config
kubectl config view

kubectl delete <pod>
kubectl delete namespace <namespace>

kubectl cluster-info
kubectl get pods --namespace=kube-system
kubectl logs heapster-5d67855584-bsf6v --namespace=kube-system
kubectl get services --namespace=kube-system monitoring-grafana monitoring-influxdb
```

### Example app

Start a new deployment with 1 pod
```bash
kubectl run guids --image=alexellis2/guid-service:latest --port 9000
kubectl get deployments
kubectl get pods
kubectl logs <podname>
```
get pod id
```bash
kubectl describe pod <podname> | grep IP:
curl <pod_ip>:9000/guid
```
expose deployment to service
```bash
kubectl expose deployment/guids

kubectl expose deployment/guids --type=NodePort  # --> http://18.195.78.165:32330/guid
```
get service ip
```bash
kubectl get services
```
now you can curl by using service ip
```bash
curl <service_ip>:9000/guid
```
scale up
```bash
kubectl scale deployment/guids --replicas=3
```
now there are 3 pods and all has different ip
```bash
kubectl get pods
```
you can curl with service id and diff pods will run
```bash
curl <service_ip>:9000/guid
```

# Kubernetes dashboard

Installation links:
- dashboard: https://github.com/kubernetes/dashboard/wiki/Installation
- heapster: https://github.com/kubernetes/heapster/blob/master/docs/influxdb.md

### How to have Heapster running
```bash
git clone https://github.com/kubernetes/heapster.git
cd heapster/deploy/kube-config/influxdb
kubectl create -f ./
# kubectl create -f deploy/kube-config/influxdb/
kubectl create -f ../rbac/heapster-rbac.yaml
```

### Fix permission error

- https://github.com/kubernetes/dashboard/issues/1803
- https://github.com/kubernetes/dashboard/issues/1800

`vim kube-dashboard-rbac-heapster.yml`:
```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: kubernetes-dashboard-rb
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
```

`kubectl create -f kube-dashboard-rbac-heapster.yml`

I am not sure if this command was useful: `kubectl create clusterrolebinding add-on-cluster-admin --clusterrole=cluster-admin --serviceaccount=kube-system:default`

### How to access to dashboard

https://github.com/kubernetes/dashboard/wiki/Accessing-dashboard

```bash
kubectl proxy --address='172.31.28.111' --accept-hosts='^.*?$'
kubectl proxy --address='0.0.0.0' --accept-hosts='^.*?$'
```
but then anybody can access to dashboard! (FIXME)

# Minikube

https://kubernetes.io/docs/getting-started-guides/minikube/

```bash
minikube start
minikube stop
minikube delete

minikube service hello-minikube --url
minikube service proxy-public --url --namespace=jhub

minikube dashboard
```

# Jupyterhub installation with Helm

https://zero-to-jupyterhub.readthedocs.io/en/latest/index.html

## Fix permissions error

`Error from server (Forbidden): nodes is forbidden: User "system:serviceaccount:jhub:default" cannot list nodes at the cluster scope`

`vim jhub-role.yml`

```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: jhub-ns-rb
subjects:
- kind: ServiceAccount
  name: default
  namespace: jhub-ns
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
```

`kubectl create -f jhub-role.yml`



kubectl --namespace=jhub-ns describe pvc 
