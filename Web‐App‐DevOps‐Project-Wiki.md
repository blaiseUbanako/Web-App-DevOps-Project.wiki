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

## Creating an AKS Cluster with IaC

## Kubernetes Deployment to AKS

* STEP1: Add new image to manifest   ie:  image: blaiseubanako/devopsnew:v1

* STEP2: Apply manifest : kubeclt apply -f application-manifest.yaml

* STEP3: Get pods.
kubectl get pods NB note port name you want to forward to

* STEP4: Forward ports
 kubectl port-forward {pod-name} 5000:5000

* STEP5:
Type 127.0.0.1:5000 into my

## CICD Pipeline with Azure DevOps

## AKS Cluster Monitoring

## AKS Integration with Azure Key Vault and Secrets management
