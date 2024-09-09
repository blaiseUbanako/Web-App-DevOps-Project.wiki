
## Kubernetes Deployment to AKS

### Deployment and Service Manifests:
 Describe the step you've taken to define the Deployment and Service manifests for your application. Explain the key concepts and configuration settings within these manifests.
* The following steps were taken to define the deployment and manifest service of the application:
* STEP1: Add new image to manifest   ie:  image: blaiseubanako/devopsnew:v1

* STEP2: Apply manifest : kubeclt apply -f application-manifest.yaml

* STEP3: Get pods.
kubectl get pods NB note port name you want to forward to

* STEP4: Forward ports
 kubectl port-forward {pod-name} 5000:5000

* STEP5:
enter 127.0.0.1:5000 into the browser to access application

### Deployment Strategy: 
* I used the RollingUpdate Deployment Strategy in order to minimise downtime and ensure the application remains accessible and operational when updates continuously come through. 

#### Testing
* The following tests were carried out:
* Test to verify a user can successfully add new order 
* Test to verify new order added is visible on the list of orders
* Test for pagination to ensure a user can move from one page to the next and back within the orders list 

### Internal Application distribution
I plan to distribute the application to internal users through one of the following means: 
* Using Azure cloud based platform, I will consider hosting the application in a private network within a cloud environment and Configure access controls to only allow internal users to connect via VPN or dedicated private endpoints. 

### Suggestions on sharing application with external users
* via virtual networks

