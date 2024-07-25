## Defining Network Services within IaC

I've taken the following steps in defining Network Services:
### Created Terraform Project and Modules
I created a terraform directory with the necessary modules and configuration files and initialised terraform. 
After confirming the execution plan, I pushed the IaC code files to the main project github repository, whilst ensuring large files such as .tfstate are ignored
The following files were defined:
main.tf: Configuration file
variables.tf: That holds variables and enables us not to hard code reusable or sensitive information in the configuration file
outputs.tf: Four our output artifacts

#### Commands used
Terraform init: To initialise the terraform directory
Terraform plan: To create an execution plan provides a preview of the changes that terraform will make to the infrastructure
Terraform apply: To apply terraform changes to the infrastructure

#### Steps
Defining network modules input variables
Defining Network resources and NSG Rules
Defining Output variables
Initializing the Networking module
