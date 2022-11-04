1.Which cloud model uses some datacenters focused on providing cloud services to anyone that wants them, and some data centers that are focused on a single customer?

Cloud computing is the delivery of computing services over the internet.

 2.Which cloud model uses some datacenters focused on providing cloud services to anyone that wants them, and some data centers that are focused on a single customer?
The hybrid cloud model is a combination of public cloud and private cloud, using both datacenters dedicated solely to one customer and datacenters that are shared with the public.

3. According to the shared responsibility model, which cloud service type places the most responsibility on the customer?
IaaS places the most responsibility on the consumer, with the cloud provider being responsible for the basics of physical security, power, and connectivity.


1. Which type of scaling involves adding or removing resources (such as virtual machines or containers) to meet demand?
 
Horizontal scaling
 Horizontal scaling is adding or subtracting the number of resources.
 
 
2. What is characterized as the ability of a system to recover from failures and continue to function?
Reliability
 
 Reliability is the ability of a system to recover from failures and continue to function, and it is one of the pillars of the Microsoft Azure Well-Architected Framework.


1. Which cloud service type is most suited to a lift and shift migration from an on-premises datacenter to a cloud deployment?
Infrastructure as a Service (IaaS)
 With an IaaS service type, you can approximate your on-premises environment, making a lift-and-shift transition to the cloud relatively straightforward.
 
2. What type of cloud service type would a Finance and Expense tracking solution typically be in?
 
Software as a Service (SaaS)
SaaS provides access to software solutions, such as finance and expense tracking, email, or ticketing systems.

1. How many resource groups can a resource be in at the same time?
One
A resource can only be in one group at a time.
 
2. What happens to the resources within a resource group when an action or setting at the Resource Group level is applied?
 
The setting is applied to current and future resources.
Resources inherit permissions from their resource group.
 
3. What Azure feature replicates resources across regions that are at least 300 miles away from each other?
Region pairs
Most Azure regions are paired with another region within the same geography (such as US, Europe, or Asia) at least 300 miles away.
 
 
1. Which Azure Virtual Machine feature staggers updates across VMs based on their update domain and fault domain?
Availability sets
 Availability sets stagger VM updates based on their update and fault domains.
 
 
2. Which Azure service allows users to use a cloud hosted version of Windows from any location and connect from most modern browsers?
Azure Virtual Desktop
Azure Virtual Desktop provides access to a cloud-hosted version of Windows, and it works with most modern browsers.
 
 
1. Which tool automatically keeps files between an on-premises Windows server and an Azure cloud environment updated?
Azure File Sync
Azure File Sync maintains a bidirectional synchronization of files between your on-premises and cloud Windows servers.
 
2. Which storage redundancy option provides the highest degree of durability, with 16 nines of durability?
 
Geo-zone-redundant-storage
Geo-redundant storage (GRS) and geo-zone-redundant storage (GZRS) both provide 16 nines of durability.
3. Which Azure Storage service supports big data analytics, as well as handling text and binary data types?
Azure Blobs
Azure Blobs is a massively scalable object store for text and binary data. Azure Blobs also includes support for big data analytics through Data Lake Storage Gen2.
 
1. Which Azure Active Directory tool can vary the credentials needed to log in based on signals, such as where the user is located?
Conditional Access
 Conditional Access is a tool that Azure Active Directory uses to allow (or deny) access to resources based on identity signals. Conditional Access might challenge you for a second authentication factor if your sign-in signals are unusual or from an unexpected location.
 
 
2. Which security model assumes the worst-case security scenario, and protects resources accordingly?
Zero trust
 Zero Trust is a security model that assumes the worst case scenario and protects resources with that expectation
3. A user is simultaneously assigned multiple roles that use role-based access control. What are their actual permissions? The role permissions are: Role 1 - read || Role 2 - write || Role 3 - read and write.
 
Read and write
Role-based access control, using an allow model, grants all of the permissions assigned in all of the assigned roles.
 
 
1. What Azure feature can help stay organized and track usage based on metadata associated with resources?
Tags
Correct. Tags allow you to associate metadata with a resource to help keep track of resource management, costs and optimization, security, and so on.
2. What’s the best method to estimate the cost of migrating to the cloud while incurring minimal costs?
 
Use the Total Cost of Ownership calculator to estimate expected costs.
Correct. The Total Cost of Ownership calculator lets you input your current infrastructure and requirements and provides you an estimate for running in the cloud.
 
 
1. How many parameters does an Azure Blueprint Artifact need to be valid?
0
Correct. It is possible for artifacts to have no additional parameters. An example is the Deploy threat detection on SQL servers policy, which requires no additional configuration.
 
2. How can you prevent non-compliant resources from being created, without having to manually evaluate each resource as it’s created?
Azure Policy
Correct. Azure policy lets you create policies and initiatives (groups of policies) that prevent non-compliant resource from being created.
 
1. What service helps you manage your Azure, on-premises, and multi-cloud environments?
Azure Arc
 Correct. Azure Arc, working with Azure Resource Manager, lets you extend your Azure compliance and monitoring to your hybrid and multi-cloud configurations.
 
2. What two components could you use to implement a “infrastructure as code” deployment?
Azure Blueprints and ARM Templates
Correct. Azure Blueprints applies policies in an automated fashion and ARM Templates allow you to deploy your resource as code. Using the two together helps ensure that you’re deploying consistent, compliant resources.
 
 
ARM templates
Infrastructure as code is a concept where you manage your infrastructure as lines of code. Leveraging Azure Cloud Shell, Azure PowerShell, or the Azure CLI are some examples of using code to deploy cloud infrastructure. ARM templates are another example of infrastructure as code at work.
 
 
1. Which is not one of the recommendation categories for Azure Advisor?
 
Capacity
Correct. The five recommendation categories for Azure Advisor are: Reliability, Security, Performance, Operational Excellence, and Cost.
 
 
Reliability is used to ensure and improve the continuity of your business-critical applications.
Security is used to detect threats and vulnerabilities that might lead to security breaches.
Performance is used to improve the speed of your applications.
Operational Excellence is used to help you achieve process and workflow efficiency, resource manageability, and deployment best practices.
Cost is use
 
2. You receive an email notification that virtual machines (VMs) in an Azure region where you have VMs deployed is experiencing an outage. Which component of Azure Service Health will let you know if your application is impacted?
 
Resource health
Correct. Resource Health is a tailored view of your actual Azure resources. It provides information about the health of your individual cloud resources
 
 
 
 
 reff:
https://learn.microsoft.com/en-us/certifications/exams/az-900

https://www.examtopics.com/exams/microsoft/az-900/
 https://www.reddit.com/r/AzureCertification/comments/himunc/study_notes_for_az900_passed_with_9801000/

