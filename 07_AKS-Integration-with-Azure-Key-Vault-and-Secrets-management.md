
* Azure Key Vault was set up and key Vault secrete officer role assigned to ensure security and efficient management of Azure Key Vault
The following secrets were stored: 
* server:server
* username:username
* database:database
* password:password

The Key Vault is used to ensure security of the application . The key vault is used to ensure no hard coded sensitive information is committed to git (which could be compromised)

The following steps were taken to integrate the secrets. 
* Create Azure Key Vault in Azure portal
* Create secrets taking note of the assigned variables
* Create role assignment: Key Vault Secrets Officer"
* Enable managed Identity for resource group
* Update application code to reference newly created key vault variables
* Document the modifications made to the application code to incorporate manage identity credentials for secure retrieval of database connection details
