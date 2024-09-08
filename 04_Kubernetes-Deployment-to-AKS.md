
## Kubernetes Deployment to AKS

* STEP1: Add new image to manifest   ie:  image: blaiseubanako/devopsnew:v1

* STEP2: Apply manifest : kubeclt apply -f application-manifest.yaml

* STEP3: Get pods.
kubectl get pods NB note port name you want to forward to

* STEP4: Forward ports
 kubectl port-forward {pod-name} 5000:5000

* STEP5:
Type 127.0.0.1:5000 into the browser to access application

### ToDo
* Deployment and Service Manifests: Describe the step you've taken to define the Deployment and Service manifests for your application. Explain the key concepts and configuration settings within these manifests.
* Deployment Strategy: Share the deployment strategy you've chosen and the reason behind your selection. Explain why this strategy aligns with your application's requirements and how it benefits the deployment.
* Testing and Validation: Outline the process of testing and validating your application after deployment. Describe the tests you've conducted and how they ensure the functionality and reliability of your application within the AKS cluster.
* Include a section detailing how you plan to distribute the application to other internal users within your organization without relying on port forwarding. 
* Describe the steps and mechanisms you would use to make the application accessible to team members. Additionally, discuss how you would share the application with external users if the need arises. Highlight any considerations or additional steps required to provide external access securely.
