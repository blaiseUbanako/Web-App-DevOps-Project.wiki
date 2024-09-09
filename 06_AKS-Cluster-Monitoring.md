
## AKS Cluster Monitoring
### To Do
* Update the README file in your project repository with comprehensive information about your monitoring strategy for the AKS cluster. The documentation should include the following:

* Detail the specific Metrics Explorer charts used to monitor the AKS cluster. Explain the significance of each chart, the metrics they track, and how to interpret the data they provide. Include screenshots to enhance clarity.

* Monitoring was initiated by enabling container insights for AKS in order to collect real-time in-depth performance and diagnostic data.
* The following monitoring matrices and charts were used: 
* Average Node CPU Usage: This chart allows you to track the CPU usage of the AKS cluster's nodes. Monitoring CPU usage helps ensure efficient resource allocation and detect potential performance issues.
* Average Pod Count: This chart displays the average number of pods running in the AKS cluster. It's a key metric for evaluating the cluster's capacity and workload distribution.
* Used Disk Percentage: Monitoring disk usage is critical to prevent storage-related issues. This chart helps you track how much disk space is being utilized.
* Bytes Read and Written per Second: Monitoring data I/O is crucial for identifying potential performance bottlenecks. This chart provides insights into data transfer rates.
* These charts were pinned to my dashboard for visualization.

* Describe the various logs analyzed through Log Analytics. Include sample logs entries to illustrate their content and relevance.
![image](https://github.com/user-attachments/assets/908d29f2-7861-4d73-8a98-48732b8857d4)

Alarms: 
Alarms were provisioned for monitoring when certain thresholds were met:
An alert rule was set up to trigger an alarm when the used disk percentage in the AKS cluster exceeds 90%. This alert is vital because it helps you proactively detect and address potential disk issues that could lead to performance degradation and service interruptions. 
The alert rule was adjusted below 90% threshold to allow for triggers when performance degraded due to CPU usage at 90% 


* Provide details into the configurations of the alarms provisioned for your monitoring system. Explain the conditions and thresholds that trigger these alarms.
* Outline the potential procedures and strategies you would use to respond to the alarms. Describe the steps you would take when specific alarms are triggered, such as how to scale resources, allocate additional capacity, troubleshoot potential issues, and maintain the operational efficiency of the AKS cluster.
