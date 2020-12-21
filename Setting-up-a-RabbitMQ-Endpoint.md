One option to spin up a RabbitMQ endpoint is to use Azure Kubernetes Service.

1. Create an [Azure Kubernetes Service Cluster](https://docs.microsoft.com/azure/aks/tutorial-kubernetes-deploy-cluster)
1. [Install Helm](https://docs.microsoft.com/en-us/azure/aks/kubernetes-helm)
1. Install the RabbitMQ Helm Chart

  ```cli
  helm install rabbitmq --set auth.username=user,auth.password=PASSWORD,service.type=LoadBalancer 
  bitnami/rabbitmq
  ```

  This will create a rabbitMQ in your cluster with the username `user`, the password `PASSWORD` and it will be externally available at an IP Address provided by Kubernetes.

4. View the status of the deployment and wait for it to be `Running`  
  `kubectl get pods`
5. Copy the external IP for the RabbitMQ service  
  `kubectl get svc rabbitmq`

You can now use your IP Address and RabbitMQ instance to develop and test against the Azure Functions trigger and binding with the below connection string:

`amqp://user:PASSWORD@yourExternalIp:5672`

To use the RabbitMQ Management server, go to "http://yourExternalIp:15672/" in your browser.