# Minikube

https://kubernetes.io/docs/getting-started-guides/minikube/

```bash
minikube start
minikube stop
# if you get error "error: You must be logged in to the server (Unauthorized)", you can delete and re-start minikube cluster
minikube delete

minikube service hello-minikube --url
minikube service proxy-public --url --namespace=jhub

minikube dashboard
```

```
git clone
cd zero-to-jupyterhub
helm install ./jupyterhub --name=jhub --namespace=jhub-ns -f ~/.../ilcm/helm/config_v0_8_1_local.yaml -f ~/.../ilcm/helm/config_local.yaml --timeout=36000 --debug
helm upgrade -f ~/.../ilcm/helm/config_v0_8_1_local.yaml -f ~/.../ilcm/helm/config_local.yaml jhub ./jupyterhub --debug

echo $(minikube service proxy-public --namespace=jhub-ns --url)
```