
### Defining the AKS cluster
The following steps were taken to define the AKS Cluster
* Define project main configuration
* Integrate the Networking module
* Integrate the cluster module
* Apply the main configuration
* Accessing the AKS Cluster via Azure portal

### Output Variables in the AKS module
* The following output variables were defined:
* aks_cluster_name 
* aks_cluster_id
* aks_kubeconfig

### Input Variables in the AKS module
* aks_cluster_name
* aks_cluster_location
* kubernetes_version
* service_principal_client_id
* service_principal_client_secret
* subscription_id
* resource_group_name
* vnet_id
* control_plane_subnet_id
* worker_node_subnet_id
* aks_nsg_id
* location
* vnet_address_space
* vnet_name
* cluster_location
* dns_prefix
* tenant_id
