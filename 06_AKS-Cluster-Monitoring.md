
## AKS Cluster Monitoring
### To Do
* Update the README file in your project repository with comprehensive information about your monitoring strategy for the AKS cluster. The documentation should include the following:

### Charts and matrices
* Monitoring was initiated by enabling container insights for AKS in order to collect real-time in-depth performance and diagnostic data.
* The following monitoring matrices and charts were used: 
* Average Node CPU Usage: This chart allows you to track the CPU usage of the AKS cluster's nodes. Monitoring CPU usage helps ensure efficient resource allocation and detect potential performance issues.
* Average Pod Count: This chart displays the average number of pods running in the AKS cluster. It's a key metric for evaluating the cluster's capacity and workload distribution.
* Used Disk Percentage: Monitoring disk usage is critical to prevent storage-related issues. This chart helps you track how much disk space is being utilized.
* Bytes Read and Written per Second: Monitoring data I/O is crucial for identifying potential performance bottlenecks. This chart provides insights into data transfer rates.
* These charts were pinned to my dashboard for visualization.
![image](https://github.com/user-attachments/assets/908d29f2-7861-4d73-8a98-48732b8857d4)
![image](https://github.com/user-attachments/assets/8e9f9699-ddfa-40a9-ba7e-fe245786103a)
![image](https://github.com/user-attachments/assets/89518c31-7c3e-4cb3-b71a-ebddce9a76be)
![image](https://github.com/user-attachments/assets/774c41ab-9cbf-45db-a548-67360e3cc14c)

* Describe the various logs analyzed through Log Analytics. Include sample logs entries to illustrate their content and relevance.
### Logs
* This is useful to visualise real time issues that could come up. By configuring Log Analytics to search for warning values in container logs, you proactively detect issues or errors within your containers, allowing for prompt troubleshooting and issues resolution
* Log analytics were configured to analyse the following:
* Average Node CPU Usage Percentage per Minute: This configuration captures data on node-level usage at a granular level, with logs recorded per minute
* Average Node Memory Usage Percentage per Minute: Similar to CPU usage, tracking memory usage at node level allows you to detect memory-related performance concerns and efficiently allocate resources
* Pods Counts with Phase: This log configuration provides information on the count of pods with different phases, such as Pending, Running, or Terminating. It offers insights into pod lifecycle management and helps ensure the cluster's workload is appropriately distributed.
* Monitoring Kubernetes Events: Monitoring Kubernetes events, such as pod scheduling, scaling activities, and errors, is essential for tracking the overall health and stability of the cluster

### Alarms: 
Alarms were provisioned for monitoring when certain thresholds were met:
An alert rule was set up to trigger an alarm when the used disk percentage in the AKS cluster exceeds 90%. This alert is vital because it helps you proactively detect and address potential disk issues that could lead to performance degradation and service interruptions. 
The alert rule was adjusted below 90% threshold to allow for triggers when performance degraded due to CPU usage at 90% 


* Provide details into the configurations of the alarms provisioned for your monitoring system. Explain the conditions and thresholds that trigger these alarms.
* Outline the potential procedures and strategies you would use to respond to the alarms. Describe the steps you would take when specific alarms are triggered, such as how to scale resources, allocate additional capacity, troubleshoot potential issues, and maintain the operational efficiency of the AKS cluster.
