# Welcome to the Web-App-DevOps-Project wiki!

## Application Containerization Process: 
I've taken the following steps to containerize the application:
*  Created a Docker directory at the root of the project
*  Created a DockerFile
*  Built an image from the DockerFile
*  Tagged the docker image with version number
*  Ran the docker container and accessed via the web using predefined exposed ports
*  Tested the dockerised version of the application to ensure it works as expected
*  Pushed the image to Docker Registry

### Docker Commands:
The following Docker commands were used
Build DockerFile :       docker build -t web-app-devops-project .
Run Docker Container:    docker run -p 5000:5000 web-app-devops-project
Tag Docker Image:        docker tag web-app-devops-project blaiseubanako/web-app-devops-project:V1.
Push to Docker registry: docker push blaiseubanako/web-app-devops-project:V1.


### Image Information: 
Image Name: blaiseubanako/web-app-devops-project:V1.
Tag: V1.
Operating system: linux
Architecture: amd64
image URL: https://hub.docker.com/repository/docker/blaiseubanako/web-app-devops-project/

### Image Use
pull docker image from the image URL above
Run image : docker run -p 5000:5000 web-app-devops-project
navigate to url: http://127.0.0.1:5000/?page=1 

## Defining Network Services within IaC

I've taken the following steps in defining Network Services:
### Created Terraform Project and Modules 
* Defining network modules input variables
* Defining Network resources and NSG Rules
* Defining Output variables
* Initializing the Networking module
* After confirming the execution plan using terraform plan, I pushed the IaC code files to the main project github repository, whilst ensuring large files such as .tfstate are ignored

The following files were defined:
* main.tf: Configuration file
* variables.tf: That holds variables and enables us not to hard code reusable or sensitive information in the configuration file
* outputs.tf: Four our output artifacts

#### Commands used
* Terraform init: To initialise the terraform directory
* Terraform plan: To create an execution plan provides a preview of the changes that terraform will make to the infrastructure
* Terraform apply: To apply terraform changes to the infrastructure


## Defining Network Services with IaC
* Outline the steps taken to define the networking resources using Terraform, including details such as each resource created, their purpose, and any dependencies. 
* Document the input and output variables throughout the module.

## Creating an AKS Cluster with IaC
* Thoroughly document the process of provisioning an AKS cluster using Infrastructure as Code (IaC) by updating the README file on your project repository. 
* Outline the steps taken to define the cluster, and document the input and output variables used in this module.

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

## CICD Pipeline with Azure DevOps
* The specific configurations and settings of the CI/CD pipeline. 
* This should include information about the source repository, build pipeline, release pipeline, and integration with Docker Hub and AKS.
The validation steps you performed, emphasizing how you tested the functionality of your application. 
* Make sure to note any issues encountered during the process.

## AKS Cluster Monitoring
### To Do
* Update the README file in your project repository with comprehensive information about your monitoring strategy for the AKS cluster. The documentation should include the following:

* Detail the specific Metrics Explorer charts used to monitor the AKS cluster. Explain the significance of each chart, the metrics they track, and how to interpret the data they provide. Include screenshots to enhance clarity.
* Describe the various logs analyzed through Log Analytics. Include sample logs entries to illustrate their content and relevance.
* Provide details into the configurations of the alarms provisioned for your monitoring system. Explain the conditions and thresholds that trigger these alarms.
* Outline the potential procedures and strategies you would use to respond to the alarms. Describe the steps you would take when specific alarms are triggered, such as how to scale resources, allocate additional capacity, troubleshoot potential issues, and maintain the operational efficiency of the AKS cluster.

## AKS Integration with Azure Key Vault and Secrets management
* Include information about the setup of the Azure Key Vault and about the assigned permissions, specifying the roles granted to ensure secure and efficient management of Key Vault
* Provide information about the secrets stored in Key Vault, focusing on their relevance to the application. Explain how each secret is utilized within the application.
* Outline the steps taken to integrate AKS with Key Vault, covering the setup of managed identity for AKS. Describe the process of assigning permissions to the managed identity, ensuring it has the necessary access to retrieve secrets from the Key Vault.
* Document the modifications made to the application code to incorporate manage identity credentials for secure retrieval of database connection details
