Whenever you want to expose any service which is running inside Kubernetes then there are a couple of ways to do it but the easiest one is to have an Ingress. This post will cover about ingresses, ingress definitions, ingress controllers and interaction between them.

So, I am assuming you have a basic understanding of Kubernetes and you are familiar with pods and services. To explain this quickly and in the better way, we will compare it with more traditional ways of exposing websites to the internet using Apache, NGINX or any other API gateway.

Let’s start with the definition of the following:
Ingress

We can think of it as the typical reverse proxy, where we have standard web deployments which are pointing to our app running behind the firewalls, as known as NGINX, HAProxy, Apache, Kong etc. In this proxy, if we configure something in /account/.* it goes into account service, or /address/.* goes to the address service, and so on.


Ingress Definition

To call any API, you would need a resource definition which defines things like path, host, port, etc. We can update these with the help of reverse proxy, and these definitions in Kubernetes-land is called, ingress definition here's an example of it:

Here we are creating a simple ingress definition which when a request comes on the path /foo send that call to the service echo on the port 80. We will modify this a bit more by the end of this post.
Ingress Controller

In all those standard deployments we’ve had a component with an API which is callable with some configuration. It validates the config and updates the reverse proxy for us. So, that we don’t have to log into the server again and again and update the config manually.
Image for post
Image for post



In the above diagram, we can see that Standard and Kubernetes deployment looks somewhat similar. The only difference we can catch here is instead of Proxy in Kubernetes deployment we have Ingress and Proxy controller is also named as Ingress Controller.

In the standard side, we call our component as Proxy controller, and it reads the config and updates the Proxy accordingly. On the Kubernetes side, this process is done by our Ingress Controller. The client makes the request on the Proxy or Ingress and they proxy the request on the Load balancer or to the Service in Kubernetes side.

So, now we are aware of the Kubernetes ingress and for the complete understanding, we should build a demo with all the three concepts. So, let’s get started.

Become a Certified Kubernetes Administrator (CKA)!
How to setup?

We will be deploying an Ingress to a Kubernetes Cluster and also we will create a service and configure it with the ingress to proxy requests to it.

You need to have a Kubernetes cluster to follow along with the tutorial. If you don’t have one it can be created using minikube.

$ minikube start --vm-driver=virtualbox
😄 minikube v1.5.2 on Darwin 10.15.1
🔥 Creating virtualbox VM (CPUs=2, Memory=2000MB, Disk=20000MB) ...
🐳 Preparing Kubernetes v1.16.2 on Docker '18.09.9' ...
💾 Downloading kubeadm v1.16.2
💾 Downloading kubelet v1.16.2
🚜 Pulling images ...
🚀 Launching Kubernetes ...
⌛ Waiting for: apiserver
🏄 Done! kubectl is now configured to use "minikube"$ kubectl cluster-info
Kubernetes master is running at https://192.168.99.100:8443
KubeDNS is running at https://192.168.99.100:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

A single command can help you with creating your cluster. Keep your Kubernetes master IP safe. It will be required later.

So, we have multiple kinds of Ingress but we will be using Kong in this tutorial. The benefit of using Kong is it has a reverse proxy, a fully-fledged API gateway and moreover it’s open source. If you aren’t aware of Kong you can check the official documentation. We will also be using Kong Ingress Controller.

We will be using this YAML file. It has all the necessary components which are required for the deployment. Let’s start by understanding the YAML file.

    CustomResourceDefinitions: They have mentioned a couple of CRD’s in YAML file. In layman’s language, your Kubernetes API is extensible and you can create a new definition called home.mydomain.com to store homes in Kubernetes and it can be used inside the cluster later.
    The YAML file has the same rules which allow you to configure Kong beyond a simple reverse proxy and have all the bells and whistles of an API GW, like rate limiting, authentication, logging, etc. Here they are creating these:
    1. kongconsumers.configuration.konghq.com
    2. kongcredentials.configuration.konghq.com
    3. kongingresses.configuration.konghq.com
    4. kongplugins.configuration.konghq.com
    ServiceAccount: Your Kong Ingress Controller will need a service account with certain permissions to query the Kubernetes API and update Kong.
    ClusterRole: These are the permissions we are going to give to that service account.
    ClusterRoleBinding: This one is the link between your ServiceAccount and the ClusterRole.
    ConfigMap: The Kong configuration
    Service (kong-proxy): This is the external service used to expose Kong to the internet. That’s why it has AWS LoadBalancer annotations, we are going to modify this service since we are not doing this on AWS.
    Service (kong-validation-webhook): This is an internal service used to query if the configurations provided to Kong are OK.
    Deployment: This deployment has the 2 containers that we would need
    1. proxy: This one is Kong, our API Gateway
    2. ingress-controller: This one is kong-ingress-controller

Before proceeding with the deployment we need to modify the kong-proxy service so that it can be exposed correctly. So, I am assuming you are using a cloud platform for this setup. If you are using AWS then you are good to go and execute your deployment. Else, we will assume that we don’t have any load balancer and we will be using NodePort which will expose a port on every Node.

For this, we have to modify our file and for that, we will download the file locally.

$ curl -Ohttps://raw.githubusercontent.com/Kong/kubernetes-ingress-controller/master/deploy/single/all-in-one-dbless.yaml

Here is how the kong-proxy service should look like after all the modification:

When you are done with the modification upload the file to the cloud and deploy it directly.

$ kubectl apply -f all-in-one-dbless.yaml
namespace/kong created
customresourcedefinition.apiextensions.k8s.io/kongconsumers.configuration.konghq.com created
customresourcedefinition.apiextensions.k8s.io/kongcredentials.configuration.konghq.com created
customresourcedefinition.apiextensions.k8s.io/kongingresses.configuration.konghq.com created
customresourcedefinition.apiextensions.k8s.io/kongplugins.configuration.konghq.com created
serviceaccount/kong-serviceaccount created
clusterrole.rbac.authorization.k8s.io/kong-ingress-clusterrole created
clusterrolebinding.rbac.authorization.k8s.io/kong-ingress-clusterrole-nisa-binding created
configmap/kong-server-blocks created
service/kong-proxy created
service/kong-validation-webhook created
deployment.apps/ingress-kong created

Let’s check that all is in order:

# Check deployment
$ kubectl get deployments --namespace=kong
NAME READY UP-TO-DATE AVAILABLE AGE
ingress-kong 1/1 1 1 112s# Check Custom Resource Definitions
$ kubectl get crd --namespace=kong
NAME CREATED AT
kongconsumers.configuration.konghq.com 2019-12-08T16:05:01Z
kongcredentials.configuration.konghq.com 2019-12-08T16:05:01Z
kongingresses.configuration.konghq.com 2019-12-08T16:05:01Z
kongplugins.configuration.konghq.com 2019-12-08T16:05:01Z# Check the services
$ kubectl get services --namespace=kong
NAME TYPE CLUSTER-IP EXTERNAL-IP PORT(S) AGE
kong-proxy NodePort 10.102.30.9 <none> 80:30036/TCP,443:30037/TCP 3m6s
kong-validation-webhook ClusterIP 10.98.194.253 <none> 443/TCP 3m6s

Let’s make a request to the Kubernetes master IP on the node port that we configured. If we are running on AWS or the cloud which have a load balancer instead of a master IP we will use Loadbalancer IP.

$ curl -i 192.168.99.100:30036
HTTP/1.1 404 Not Found
Date: Sun, 08 Dec 2019 22:18:35 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
Content-Length: 48
Server: kong/1.3.0{"message":"no Route matched with those values"}

From the above command, we get to know that there is no route in Kong. And to make use of this we can deploy a pod with a service.

$ curl -sLhttps://gist.githubusercontent.com/r1ckr/340c2ddee3a500d21af7051a7b9a92bb/raw/86aba5f313a48a8c493f641f59371f3c89c794bd/k8s-echoserver.yml | kubectl apply -f -service/echo created
deployment.apps/echo created

Now, we have a route at which we can forward our service. Let’s create an ingress definition and forward /foo to our echo service.

$ echo "
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
 name: demo
spec:
 rules:
 - http:
 paths:
 - path: /foo
 backend:
 serviceName: echo
 servicePort: 80
" | kubectl apply -f -

Let’s check the logs of our Kong pod:

$ kubectl logs ingress-kong-68f878bbcc-758vq proxy --namespace=kong
...
2019/12/08 23:19:14 [notice] 24#0: *86187 [lua] cache.lua:321: purge(): [DB cache] purging (local) cache, client: 127.0.0.1, server: kong_admin, request: "POST /config?check_hash=1 HTTP/1.1", host: "localhost:8444"
127.0.0.1 - - [08/Dec/2019:23:19:14 +0000] "POST /config?check_hash=1 HTTP/1.1" 201 3827 "-" "Go-http-client/1.1"
...

Here we can see the POST call to the /config path that the ingress controller does every time we post a new ingress definition.

If we make a request to our master node with the /foo path, Kong will successfully redirect that call to our echo service this time.

$ curl -i 192.168.99.100:30036/foo
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8
Transfer-Encoding: chunked
Connection: keep-alive
Date: Sun, 08 Dec 2019 22:33:07 GMT
Server: echoserver
X-Kong-Upstream-Latency: 0
X-Kong-Proxy-Latency: 2
Via: kong/1.3.0
Hostname: echo-85fb7989cc-ptjzl
...

We are done, we have successfully created a route in our Kong Ingress which allows us to call our service from outside of the cluster. If you want to learn more about Kong Ingress Controller you can check the documentation and try your hands on more plugins.
