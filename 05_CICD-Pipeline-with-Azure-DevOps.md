## CICD Pipeline with Azure DevOps
#### The following configurations were made:
* Source repository configuration
* Build pipeline configuration
* Configuration of Docker image build and pushing to Docker hub
* Setting up docker hub integrations with Azure DevOps via creating new service connections using docker hub access token
* Setting up Azure AKS integrations with Azure DevOps by creating a service connection 
#### Pipeline configuration yaml validation (www.yamllint.com)
* An online yaml validator was used to validate the pipeline yaml.
* Triggers set to ensure pipeline runs upon identifying any new commit to the main branch. 
* Updated number of concurrent pods within the application manifest to 3 and committed to the main branch. This triggered and validated the pipeline

#### Testing
* The following tests were carried out:
* Test to verify a user can successfully add new order 
* Test to verify new order added is visible on the list of orders
* Test for pagination to ensure a user can move from one page to the next and back within the orders list 
