Table of Contents
=================

* [Table of Contents](#table-of-contents)
* [Kubernetes](#kubernetes)
     * [Before you begin](#before-you-begin)
     * [After installing docker, kubectl, kubeadm, kubelet](#after-installing-docker-kubectl-kubeadm-kubelet)
     * [Kubelet Logs](#kubelet-logs)
     * [Notes on initilazing kubernetes](#notes-on-initilazing-kubernetes)
     * [Manage tokens](#manage-tokens)
     * [Important while installing flannel](#important-while-installing-flannel)
     * [Useful commands](#useful-commands)
     * [Example app](#example-app)
        * [Sock shop](#sock-shop)
        * [guid](#guid)
     * [Tear down](#tear-down)
* [Kubernetes dashboard](#kubernetes-dashboard)
     * [Certificates](#certificates)
     * [Installation](#installation)
     * [How to have Heapster running](#how-to-have-heapster-running)
     * [Fix permission error](#fix-permission-error)
     * [How to access to dashboard](#how-to-access-to-dashboard)
* [nfs-provisioner](#nfs-provisioner)
     * [On all nodes:](#on-all-nodes)
     * [On master node:](#on-master-node)
* [Jupyterhub installation with Helm](#jupyterhub-installation-with-helm)
  * [Fix permissions error](#fix-permissions-error)
  * [Installation](#installation-1)
  * [External Database - Postgresql](#external-database---postgresql)

      
# Kubernetes

Follow [the official documentation](https://kubernetes.io/docs/setup/independent/install-kubeadm/) to install kubeadm

This blog is also very useful:

- https://blog.alexellis.io/kubernetes-in-10-minutes/
- https://www.youtube.com/watch?v=6xJwQgDnMFE

### Before you begin

Stop nginx if running: `sudo systemctl stop nginx`

List actively used ports: `netstat -ntlp | grep LISTEN`

Disable swap:
```bash
cat /proc/swaps
swapoff <filename>
```

Close firewall: https://askubuntu.com/questions/724792/how-to-make-sure-that-firewall-is-off
```bash
sudo ufw status
# Status: inactive

sudo ufw disable
sudo ufw enable
```

### After installing docker, kubectl, kubeadm, kubelet

```bash
# https://github.com/kubernetes/kubeadm/issues/193
systemctl stop kubelet
systemctl stop docker
iptables --flush
iptables -tnat --flush
systemctl start kubelet
systemctl start docker

sysctl net.bridge.bridge-nf-call-iptables=1
iptables -P FORWARD ACCEPT  # needed for docker version 1.13
```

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

### Kubelet Logs

```
journalctl -u kubelet
```

### Notes on initilazing kubernetes
```bash
Error while initializing connection to Kubernetes apiserver. This most likely means that the cluster is misconfigured (e.g., it has invalid apiserver certificates or service accounts configuration) or the --apiserver-host param points to a server that does not exist. Reason: Get https://10.96.0.1:443/version: dial tcp 10.96.0.1:443: i/o timeout
Refer to the troubleshooting guide for more information: https://github.com/kubernetes/dashboard/blob/master/docs/user-guide/troubleshooting.md

kubeadm init --pod-network-cidr=10.244.0.0/16 --token-ttl=0  # for flannel network. token never expires
kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=193.175.238.28 --token-ttl=0  # for flannel network. token never expires
kubeadm init --pod-network-cidr=192.168.0.0/16  # for calico network
[kubeadm] WARNING: kubeadm is in beta, please do not use it for production clusters.
[kubeadm] WARNING: starting in 1.8, tokens expire after 24 hours by default (if you require a non-expiring token use --token-ttl 0)

# this command is used when a worker node is joining master
  kubeadm join --token 4fa465.fa7d75ca05cf6ecb 193.175.238.28:6443 --discovery-token-ca-cert-hash sha256:16ca87ccc569af0919b60aec97cf7f9799f7712aea523ea2dea54f4d19e21b13

echo '4fa465.fa7d75ca05cf6ecb' >> ~/k8s_more/token.txt
kubeadm token list >> /home/kenan/k8s_more/token.txt

kubectl get pods --namespace=kube-system
kubectl get nodes
```

### Manage tokens

https://kubernetes.io/docs/reference/generated/kubeadm/#manage-tokens

Create a token never expires: `kubeadm token create --ttl=0`

List tokens: `kubeadm token list`

Automating kubeadm: https://kubernetes.io/docs/reference/generated/kubeadm/#automating-kubeadm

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

# how to connect to a pod
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec -it hub-deployment-d7f9fcf8-lmtw5 --namespace=jhub-ns -- /bin/bash
# copy file/dir from a pod
kubectl cp jhub-ns/hub-deployment-69b7b48ddc-zb92l:/usr/local/share/jupyter/hub/templates/ ../k8s_more/

# force delete a pod
kubectl delete pods <pod-name> --grace-period=0 --force --namespace=<namespace-name>

# on master and slave nodes
sudo docker image/container ls
```

### Example app

#### Sock shop
https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/#optional-installing-a-sample-application

#### guid

https://blog.alexellis.io/kubernetes-in-10-minutes/

```bash
# Start a new deployment with 1 pod
kubectl run guids --image=alexellis2/guid-service:latest --port 9000
kubectl get deployments
kubectl get pods
kubectl logs <podname>

# get pod id
kubectl describe pod <podname> | grep IP:
curl <pod_ip>:9000/guid

# expose deployment to service
kubectl expose deployment/guids

kubectl expose deployment/guids --type=NodePort  # --> http://18.195.78.165:32330/guid
kubectl expose deployment/guids --type=NodePort  --target-port=9000

# get service IP and port
kubectl get services

# now you can curl by using service ip
curl <service_ip>:9000/guid

# scale up
kubectl scale deployment/guids --replicas=3

# now there are 3 pods and all has different ip
kubectl get pods

# you can curl with service id and diff pods will run
curl <service_ip>:9000/guid
```

### Tear down

https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/#tear-down

```
kubectl get nodes
kubectl drain <node-name> --delete-local-data --force --ignore-daemonsets
kubectl delete node <node-name>

sudo su
kubeadm reset

CTRL+D
rm -rf ~/.kube
sudo rm -rf /tmp/nfs-provisioner
```

# Kubernetes dashboard

### Certificates

NOTE: Create certificates in `~/k8s_more`

https://github.com/kubernetes/dashboard/wiki/Certificate-management#self-signed-certificate

### Installation

Do **recommended** setup: https://github.com/kubernetes/dashboard/wiki/Installation#recommended-setup

```bash
kubectl create secret generic kubernetes-dashboard-certs --from-file=$HOME/k8s_more -n kube-system
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml
```

### How to have Heapster running

https://github.com/kubernetes/heapster/blob/master/docs/influxdb.md

```bash
git clone https://github.com/kubernetes/heapster.git
cd ~/heapster/deploy/kube-config/influxdb
kubectl create -f ./
# kubectl create -f deploy/kube-config/influxdb/
kubectl create -f ../rbac/heapster-rbac.yaml
```

### Fix permission error

- https://github.com/kubernetes/dashboard/issues/1803
- https://github.com/kubernetes/dashboard/issues/1800

NOTE: this also fixes static files in sockshop app

[IMPORTANT](https://github.com/kubernetes/dashboard/wiki/Access-control#admin-privileges): Make sure that you know what you are doing before proceeding. Granting admin privileges to Dashboard's Service Account might be a security risk.

`vim ~/k8s_more/dashboard-admin.yaml`:
```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: kubernetes-dashboard
  labels:
    k8s-app: kubernetes-dashboard
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
```

`kubectl create -f ~/k8s_more/dashboard-admin.yaml`

### How to access to dashboard

https://github.com/kubernetes/dashboard/wiki/Accessing-Dashboard---1.7.X-and-above#kubectl-proxy

```bash
# ssh by binding local port 8001 to server port 8001
ssh -L 8001:localhost:8001  <user>@notebooks.gesis.org

# create a proxy server between your machine and Kubernetes API server.
kubectl proxy  # Starting to serve on 127.0.0.1:8001
# kubectl proxy --address='193.175.238.28' --accept-hosts='^.*?$' --port=8008  # but then anybody can access to dashboard!
# kubectl proxy --address='0.0.0.0' --accept-hosts='^.*?$'
```

To reach dashboard: `http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/`

# nfs-provisioner

- https://github.com/kubernetes-incubator/external-storage/tree/master/nfs

- https://github.com/kubernetes-incubator/external-storage/tree/master/nfs#running

### On all nodes:
```bash
sudo apt install nfs-common
```

### On master node:
```bash
cd ~
git clone https://github.com/kubernetes-incubator/external-storage.git
cd ~/external-storage/nfs

sudo mkdir -p /tmp/nfs-provisioner
# If SELinux is enforcing on the node, you may need to make the container privileged or change the security context of the directory on the node: sudo chcon -Rt svirt_sandbox_file_t /srv.
#sudo chcon -Rt svirt_sandbox_file_t /tmp/nfs-provisioner

# authorization
# later, you will have to ensure the pod template of the deployment/statefulset/daemonset specifies the service account you created.
kubectl create -f deploy/kubernetes/auth/serviceaccount.yaml
# you need to create a ClusterRole that lists the permissions plus a ClusterRoleBinding that grants the permissions to the service account the nfs-provisioner pod will be assigned.
sed -i 's/v1alpha1/v1/g' deploy/kubernetes/auth/clusterrole.yaml
kubectl create -f deploy/kubernetes/auth/clusterrole.yaml
# binds the "nfs-provisioner" service account in namespace default to your ClusterRole. Edit the service account name and namespace accordingly if you are not in the namespace default or named the service account something other than "nfs-provisioner".
sed -i 's/v1alpha1/v1/g' deploy/kubernetes/auth/clusterrolebinding.yaml
kubectl create -f deploy/kubernetes/auth/clusterrolebinding.yaml

# deploy nfs provisioner
# we create a Deployment and back it with some persistent storage like a hostPath volume.
echo 'kind: Service
apiVersion: v1
metadata:
  name: nfs-provisioner
  labels:
    app: nfs-provisioner
spec:
  ports:
    - name: nfs
      port: 2049
    - name: mountd
      port: 20048
    - name: rpcbind
      port: 111
    - name: rpcbind-udp
      port: 111
      protocol: UDP
  selector:
    app: nfs-provisioner
---
kind: Deployment
apiVersion: extensions/v1beta1
metadata:
  name: nfs-provisioner
spec:
  replicas: 1
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: nfs-provisioner
    spec:
      serviceAccount: nfs-provisioner
      containers:
        - name: nfs-provisioner
          image: quay.io/kubernetes_incubator/nfs-provisioner:v1.0.8
          ports:
            - name: nfs
              containerPort: 2049
            - name: mountd
              containerPort: 20048
            - name: rpcbind
              containerPort: 111
            - name: rpcbind-udp
              containerPort: 111
              protocol: UDP
          securityContext:
            capabilities:
              add:
                - DAC_READ_SEARCH
                - SYS_RESOURCE
          args:
            - "-provisioner=ilcm.external/nfs"
            - "-grace-period=10"
          env:
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: SERVICE_NAME
              value: nfs-provisioner
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
          imagePullPolicy: "IfNotPresent"
          volumeMounts:
            - name: notebooks-volume
              mountPath: /notebooks
      volumes:
        - name: notebooks-volume
          hostPath:
            path: /tmp/nfs-provisioner' > docs/demo/deployment.yaml
kubectl create -f docs/demo/deployment.yaml
# after creating deployment, you can check nfs provisioner image on slave node:
sudo docker image ls | grep quay
sudo docker container ls | grep quay

# Create a default storage class to use NFS for each PVC
echo 'kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  annotations:
     storageclass.beta.kubernetes.io/is-default-class: "true"
  name: nfs-sc
provisioner: ilcm.external/nfs
reclaimPolicy: Delete' > docs/demo/class.yaml
kubectl create -f docs/demo/class.yaml
```

For testing:
```bash
kubectl create -f claim.yaml
# Follow the documentation: https://github.com/kubernetes-incubator/external-storage/blob/master/nfs/docs/usage.md
```

# Jupyterhub installation with Helm

## Fix permissions error

`Error from server (Forbidden): nodes is forbidden: User "system:serviceaccount:jhub:default" cannot list nodes at the cluster scope`

`vim ~/k8s_more/jhub-rolebinding.yml`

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

`kubectl create -f ~/k8s_more/jhub-rolebinding.yml`

## Installation

https://zero-to-jupyterhub.readthedocs.io/en/latest/index.html

```
cd ~
git clone https://github.com/jupyterhub/zero-to-jupyterhub-k8s.git
cd ~/zero-to-jupyterhub-k8s
git checkout c3b2f00fd58dd14b7a82aeae5107eabfd40935ae
helm install ./jupyterhub --name=jhub --namespace=jhub-ns -f ~/ilcm/helm/config_v0_8_1.yaml -f ~/ilcm/helm/config.yaml --timeout=36000 --debug

# to upgrade
helm upgrade -f ~/ilcm/helm/config_v0_8_1.yaml -f ~/ilcm/helm/config.yaml jhub ./jupyterhub --debug

kubectl --namespace=jhub-ns describe pvc
```

NOTE: edit jupyterhub proxy-public service yaml in dashboard: http "nodePort": xxxxx --> http "nodePort": 30443

Configure nginx
```bash
cd /etc/nginx/conf.d
sudo ln -s ~/ilcm/deployment/nginx/jhub_nginx_test_k8s.conf jhub.conf
sudo systemctl restart nginx
```

- Extending jupyterhub setup: https://zero-to-jupyterhub.readthedocs.io/en/latest/extending-jupyterhub.html
- Configuration reference: https://zero-to-jupyterhub.readthedocs.io/en/latest/reference.html
- Customize user experienve: https://zero-to-jupyterhub.readthedocs.io/en/latest/user-experience.html

To check the generated manifests of a release without installing the chart, the '--debug' and '--dry-run' flags can be combined: `helm install ./jupyterhub --name=jhub --namespace=jhub-ns -f ~/jhub/config.yaml --timeout=36000 --debug --dry-run`

## External Database - Postgresql

```bash
su postgres
createuser jhub -P
createdb -O jhub -E UTF8 -T template0 jhub_db
```

Update config.yaml to use this external postgresql db and helm upgrade namespace.
```yaml
hub:
  db:
    type: postgres
    url: postgres+psycopg2://jhub:password@host_ip:5432/jhub_db
```


Update users table:
```sql
# ALTER TABLE users ADD COLUMN persistent_id VARCHAR(2084) NOT NULL UNIQUE;
ALTER TABLE users ADD COLUMN persistent_id VARCHAR(2084) NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN email TEXT NOT NULL DEFAULT '';
ALTER TABLE users ADD COLUMN eppn TEXT NOT NULL DEFAULT '';

delete from users where id=4;
update users set admin=true where id=5;
```
