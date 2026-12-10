## What is Prometheus Monitoring?
Prometheus is a tool created to monitor highly dynamic container environments like Kubernetes, Docker Swarm, etc.; however, it can also be used in a traditional non-container infrastructure where you have just bare servers with applications deployed directly on them. Prometheus provides a monitoring and alerting toolkit designed especially for microservices and containers. Over the past years, Prometheus has become the mainstream monitoring tool of choice in the container and microservice worlds. Prometheus is a Cloud Native Computing Foundation (CNCF) graduate project that was released in July 2016.

## Why use Prometheus for Kubernetes monitoring?
Modern DevOps is becoming more and more complex to handle manually and therefore needs more automation. Typically, we have multiple servers that run our containerized applications, and there are hundreds of different processes running on that infrastructure. Here everything is interconnected, so maintaining such a setup to run smoothly and without application downtimes is very challenging. Imagine having such a complex infrastructure with loads of servers distributed over many locations and having no insight into what is happening on the hardware level or application level, like errors, response latency, hardware being down or overloaded, running out of resources, etc. In such complex infrastructure, more things can go wrong, When we have tons of services and applications deployed, any one of them can crash and cause the failure of other services, which only have so many moving pieces, and suddenly an application becomes unavailable to users, we must quickly identify exactly out of this hundred different things went wrong and that could be difficult and time-consuming if we start debugging the system manually.
Let's understand this with the help of specific examples, Let's say that in our complex infrastructure, one specific server ran out of memory and kicked off a running container that was responsible for providing database sync between two database Pods in a Kubernetes cluster, that in turn caused those two database Pods to fail, that database was used by an authentication service that also stopped working because the database became unavailable and then application that depended on that authentication service couldn't authenticate users. Meanwhile in the User Interface the user gets an error saying "Login Failed". It is really tough to know what actually went wrong when you don't have any insight of what is going on inside the cluster. The only option we have is to start working backwards from there to find the cause and fix it.


## set up minikube(singler node cluster) 
minikube start


## apply the deployment

kubectl apply -f prometheus-deployment.yaml
## expected output
deployment.apps/prometheus-deployment created

## deploy the service

kubectl apply -f prometheus-service.yaml

## expected output


service/prometheus-service created


## inspect the pods


kubectl get pods

## verify the service

kubectl get svc

## Access prometheus from browser
Use command as seen below:
minikube service prometheus-service


## or manuall open

http://<minikube-ip>:30007


## chyecke deployment logs


kubectl logs deployment/prometheus-deployment



## Step 10: Delete Resources (Cleanup)
## If you want to remove the deployment:

kubectl delete -f prometheus-deployment.yaml
kubectl delete -f prometheus-service.yaml

Promethus GUI

<img width="953" height="377" alt="image" src="https://github.com/user-attachments/assets/e8382e89-f657-43ce-b8bc-26ad8c1a3802" />


Grafana GUI

<img width="712" height="415" alt="image" src="https://github.com/user-attachments/assets/2d335a81-8c95-4fd0-9635-a2993d0661d7" />