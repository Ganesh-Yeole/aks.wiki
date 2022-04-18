                    Kubernetes Molecule 
on the Azure Cloud
Quickstart Deployment Guide

April 2022

This quickstart was created by Boomi. Quickstarts are automated reference deployments that use ARM templates to deploy key technologies on Azure, following Azure best practices.
The quickstart is hosted in this GitHub repository.
Overview
This deployment guide provides step-by-step instructions for deploying a Molecule on the Azure Cloud leveraging the Azure Kubernetes Service (AKS) for horizontal scalability.
This quickstart is for users with access to the Boomi integration platform as a service (iPaaS) who wish to host the runtime component on Azure. It enables you to deploy a Boomi Molecule cluster on Azure and administer it through the Boomi AtomSphere platform.
Boomi Molecule on Azure
The Boomi service is a minimal-code, cloud-based iPaaS that enables customers to design, deploy, manage, and govern all their data across their hybrid and software as a service (SaaS) applications by intelligently connecting your applications.
The Boomi Molecule is a single-tenant, clustered runtime that runs separately from the platform. The enterprise-grade version of a Boomi Atom runtime, the Boomi Molecule can be deployed across multiple servers to enhance load balancing, parallel processing, scalability, and ensure high availability for mission-critical integration processes. This quickstart is a Kubernetes deployment of a Molecule. Kubernetes relies on the Molecule docker image and allows for an elastic runtime that can scale out and scale in based on workload.
Azure costs
You are responsible for the cost of the Azure services and any third-party licenses used as a result of executing this quickstart and running the resulting AKS Molecule. There is no additional cost for using the quickstart other than the required Boomi licensing.
The quickstart ARM template includes configuration parameters that you can customize. Some of the settings, such as the instance type, affect the cost of deployment. For cost estimates, see the pricing pages for each Azure service you use. Prices are subject to change.
After you deploy the quickstart, you should make use of the Azure Cost Management + Billing resources to monitor usage and estimate monthly costs.
Software licenses
This deployment requires an active subscription for the Boomi platform and an available Molecule license
.

Architecture
Deploying this quickstart for a new virtual network with default parameters builds the following Boomi environment in the Azure Cloud.

Figure 1. Quickstart architecture for Kubernetes Molecule on Azure
The quickstart sets up the following:
A Resource group with a virtual network according to Azure best practices, to provide you with your own virtual network on Azure.
AKS Subnet
Application Gateway Subnet
Virtual Machine Subnet
NetApp file subnet
NAT Gateway
Azure Key Vault with secret
NetApp account with capacity and volume
Application Gateway.
Azure Kubernetes cluster (including virtual machine scale sets)
Bastion Virtual Machine
Planning the deployment
Specialized knowledge
This deployment requires a moderate level of familiarity with Azure services. If you are new to Azure, visit the Getting Started Resource Center and Azure Learning and Certification resources. These sites provide materials for learning how to design, deploy, and operate your infrastructure and applications on the Azure Cloud.
This quickstart assumes familiarity with basic concepts of networking, bastion hosts, volume sizing, and compute performance. It also assumes familiarity with the Boomi parameters that are required when deploying a Molecule cluster. These parameters include Molecule Name, Account Id, Username, Password, etc. If you don’t have Boomi credentials (email address and password), you can enter an Email and AtomSphere API token provided by your system administrator into the Boomi API token field.
If you are an administrator, you can refer to the Boomi documentation for guidance regarding how to create an AtomSphere API token.
This quickstart follows the patterns for Unattended Boomi Molecule deployments found in the Boomi documentation.
Azure account
If you don’t already have an Azure account, create one at https://portal.azure.com by following the on-screen instructions and adding a subscription.
Your Azure account is automatically signed up for all Azure services. You are charged only for the services you use.

Technical requirements
Before you launch the quickstart, review the following information and ensure that your account is properly configured. Otherwise, deployment might fail.
Resource quotas
If necessary, request service quota increases for the following resources. You might need to request increases if your existing deployment currently uses these resources and if this quickstart deployment could result in exceeding the quotas. The Quotas console displays your usage and quotas for some aspects of some services. For more information, see Azure service quotas documentation.
Resource
This deployment uses
Public IP addresses
4
Prefix IP addresses
1
Application Gateway
1
Standard_DS1_v2 instances (default size)
1
Standard_D4_v4 instances   (default size)
4
NetApp File volume
1
Azure Kubernetes Cluster
1
Azure Key Vault Secret
1

 
Supported Azure Regions
For any quickstart to work in a Region, all the services it deploys must be supported in that Region. You can launch a quickstart in any Region and see if it works. If you get an error such as “Not Supported region,” the quickstart is not supported in that Region. 
For an up-to-date list of Azure Regions and the Azure services they support, see Azure Regional Services.
IAM permissions
Before launching the quickstart, you must sign into Azure with IAM permissions for the resources that the template deploys, see Assign Azure roles.
Prepare your Boomi account
Ensure your Boomi account has at least one available Molecule license. Ensure you have a valid Account ID, Username/AtomSphere API Token, or Username/Password.
Authentication
There are two authentication options:
Deploy with Account ID, Username and AtomSphere API Token (MFA compatible).
Deploy with Account ID, Username, and Password   (Not MFA compatible).
You will need to choose one method or the other. If you are unsure of how to create an AtomSphere API Token, see Adding new API Tokens for steps or contact your administrator.
Deployment steps
Sign into your Azure account
Sign into your Azure account at http://portal.azure.com/  with a valid subscription and all the required IAM Permissions. Make sure that your Azure account is configured correctly, as discussed in the Technical requirements section above.
Launch the Quickstart
Follow the steps indicated in the quickstart README.md instructions, and click the “Deploy to Azure” button to launch the ARM template.
Azure Kubernetes Molecule Quickstart - README.md
The quickstart wizard will take you through five groupings of parameters::

Each deployment takes about 30 minutes to complete.
In the following tables we provide a listing of all the parameters that you will encounter in the deployment wizard. Many of the parameters will already be populated with default values which typically should be left as is, but if you need to override them, you can.
 Parameters
Table 1. Basics configuration
Parameter label (name)
Default value
Description
Subscription
Requires input
Select the valid subscription from the list
Resource group
Requires input
Select existing or create new resource group to deploy the azure services
Username
Requires input
Create a new Username to login to the bastion host.
Password
Requires input
Create a Password to login to the bastion host.

Table 2. Azure Infrastructure Configuration
Parameter label (name)
Default value
Description
Virtual Network Address Prefixes
10.0.0.0/16
Specifies the address prefixes of the virtual network
AKS Subnet Address Prefix


10.0.0.0/18
Specifies the address prefix of the subnet hosting the system node pool of the AKS cluster
Application Gateway Subnet Address Prefix


10.0.64.0/24
Specifies the address prefix of the subnet which contains the Application Gateway
Virtual Machine Subnet Address Prefix


10.0.65.0/24
Specifies the address prefix of the subnet which contains the virtual machine
NetApp File Subnet Address Prefix


10.0.66.0/24
Specifies the NetApp File subnet IP prefix. This prefix must be within vnet IP prefix address space
Remote Access CIDR


0.0.0.0/0
The CIDR IP range that is permitted to access the bastion instances. We recommend that you set this value to a trusted IP range
Virtual machine size
1x Standard DS1 v2
Virtual machine size for bastion host
Net App Service Level
Premium
Target performance for the capacity pool. Service level: Ultra, Premium, or Standard. Select the correct Netapp service level to avoid performance issues. For e.g. for heavy deployment processes in the molecule you must go with Premium or Ultra and if the load is minimum go with the Standard to avoid additional cost.

Ultra:
The Ultra storage tier provides up to 128 MiB/s of throughput per 1 TiB of capacity provisioned.

Premium:
The Premium storage tier provides up to 64 MiB/s of throughput per 1 TiB of capacity provisioned.

Standard:
The Standard storage tier provides up to 16 MiB/s of throughput per 1 TiB of capacity provisioned.
Application Gateway SSL Certificate Data
Requires Input
Create CA signed SSL certificate in PFX format and convert into base64 encoded format with no password.
Windows command -
certutil -encode {YOUR_PFX_FILE} {CONVERTED_FILE_NAME}
(Note- Please make sure to remove
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE----- 
from the encoded file before input)

Table 3. Kubernetes Configuration
Parameter label (name)
Default value
Description
AKS Cluster Kubernetes Version


1.21.2
Check the available kubernetes versions that are supported  for the selected region and specify the correct version.
AKS Cluster Enable Private Cluster
False
Check creates the cluster as a private cluster or not

A Public Azure Kubernetes Service cluster has a public IP address for the API Server and a Private AKS cluster has a private IP address for its API server endpoint. In both the Public AKS Cluster and the Private AKS cluster the Worker Nodes have a Private IP address.
AKS Cluster SKU Tier
Paid
Specifies the tier of a managed cluster SKU: Paid or Free.
Clusters on free tier by contrast come with fewer replicas and limited resources for the control plane and are not suitable for production workloads.
System Node Pool Virtual Machine Size
Standard_D4_v4
Specifies the VM size of nodes in the system node pool
User Node Pool Virtual Machine Size
Standard_D4_v4
Specifies the VM size of nodes in the user node pool
AKS Cluster Service CIDR
10.0.67.0/24
A CIDR notation IP range from which to assign service cluster IPs. It must not overlap with any Subnet IP ranges
AKS Cluster DNS Service IP
10.0.67.10
Specifies the IP address assigned to the Kubernetes DNS service. It must be within the Kubernetes service address range specified in service CIDR.
AKS Cluster Pod CIDR
10.0.128.0/18
Specifies the CIDR notation IP range from which to assign pod IPs when kubenet is used
AKS Cluster Docker Bridge CIDR
172.17.0.1/16
Specifies the CIDR notation IP range from which to assign pod IPs when kubenet is used
AKS Node Pool Availability Zones
1
Specifies the availability zones for the agent nodes in the system and user node pools.
Availability zones are not supported in all the regions. Please check the Use availability zones in Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Docs to check supported regions.
User Node Pool Agent Count
3
Specifies the number of agents (VMs) to host docker containers in the user node pool. Allowed values must be in the range of 1 to 100 (inclusive). The default value is 3
User Node Pool Min Count
3
Specifies the minimum number of nodes for auto-scaling for the user node pool
User Node Pool Max Count
10
Specifies the maximum number of nodes for auto-scaling for the user node pool
Pod CPU Size
1000m
The maximum combined CPU limits for all the containers in the Namespace.1000m indicates a container in a pod needs one full core to run.
Pod Memory Size
1024Mi
The maximum combined Memory limits for all containers in the Namespace. 1024Mi indicates 1024 megabytes memory needed for a container in a pod.
Persistent Volume Size
250Gi
Specifies kubernetes persistent volume size. 250Gi indicates 250 Gigabytes of external storage for the container workspace.





Table 4. Boomi Molecule configuration
Parameter label (name)
Default value
Description
Boomi Authentication Type
Token
Boomi Platform Authentication Type. Boomi AtomSphere API Token or Password.
Boomi username
Requires Input
The email account associated with the Boomi account.
Boomi password 
Blank string
The password associated with the Boomi account.
Boomi API token 
Blank string
Specifies Boomi AtomSphere API Token
Boomi molecule cluster name 
Boomi_Molecule_AKS
The name for the Boomi Molecule cluster

 
Test the deployed Molecule
To view the Molecule in the Boomi AtomSphere platform, log in to your  Boomi account, navigate to the Manage drop-down menu, and choose Atom Management. The newly created Molecule cluster should be displayed.

Figure 2. Boomi Atom Management with a newly created AKS Molecule
The Molecule will be under “Unattached Atoms”.  You can drag and drop the Molecule to any environment and deploy workloads to that Molecule. 
Security
This quickstart deploys a bastion host and a Boomi Molecule into an Azure VNet. The bastion host is the only means of accessing the Boomi Molecule cluster at a command-line level.
Other useful information
Infrastructure performance monitoring
Monitoring the CPU, network, storage performance etc. of the Azure resources that power the Boomi Molecule can be through Azure Monitor.
FAQ
Q. I encountered a NetcfgInvalidSubnet-Subnet ‘subnet_name’ is not valid in the virtual network ‘virtual_network_name’.


A.The subnets IP’s in the virtual networks should not overlap. Please make sure to not have the same IP ranges for 2 subnets and subnet IP’s range should belong to a virtual network.
 
Q. I encountered a BadRequest-The VM SKUs chosen for agentpool(s) AgentPoolProfile:userpool are restricted by AKS. This is typically due to small CPU/Memory. 



A. VM sizes with less than 2 CPUs may not be used with AKS. AKS requires nodes to use VM sizes with at least 2 CPUs. Please see https://aka.ms/aks/restricted-skus for more details.



Q.I encountered an ApplicationGatewayKeyVaultSecretException- Problem occurred while accessing and validating KeyVault Secrets associated with Application Gateway.



A.Please input base64 encoded format SSL certificate key to Application gateway. Please use below windows command to convert pfx certificate to base64 encoded format with no password.

certutil -encode {YOUR_PFX_FILE} {CONVERTED_FILE_NAME}

(Note- Please make sure to remove
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE----- 
 from the encoded file before input)
 

Q.I encountered a VaultAlreadyExists-The vault name is already in use error when I launched the quickstart.
 
 
 
A.Vault names are globally unique, so it is possible that the name is already taken. If you are sure that the vault name was not taken, then it is possible that a vault with the same name was recently deleted but not purged after being placed in a recoverable state. If the vault is in a recoverable state, then the vault will need to be purged before reusing the name.
 
 
Q.I encountered an AgentPoolK8sVersionNotSupported- AKS Version is not supported in this region error when I launched the quickstart.


A. Run the below command in Azure PowerShell and check which versions are supported in the region that you are using for the quickstart and use a supported version.
az aks get-versions --location region-name

Q. I encountered an AvailabilityZoneNotSupported-Availability zone is not supported in region error when I launched the quickstart.

A. Availability zones are not supported in all the regions. Please check the Use availability zones in Azure Kubernetes Service (AKS)-Azure Kubernetes Service | Microsoft Docs to check supported regions.
 
Q. I encountered a DeploymentFailed-Deployment 'BoomiAKSQuickStart' could not be found when I launched the quickstart.



A. Check the output of BoomiLicenseValidation deployment and if its shows failed then there are three possibilities:
Entered wrong Username/password/AccountID
Entered wrong Username/API Token/AccountID
Molecule licenses are not available 
Selected AuthenticationType as Token and entered password and vice versa


Q. I encountered a CreateVMSSAgentPoolFailed-AKS encountered an internal error while attempting the requested Creating operation. AKS will continuously retry the requested operation until successful or a retry timeout is hit. 

A. This error comes due to network issues. Kindly delete the deployment and launch a new deployment.
 
 
 
Customer responsibility
After you successfully deploy this quickstart, confirm that your resources and services are updated and configured — including any required patches — to meet your security and other needs. For more information, see the Microsoft Azure Shared Responsibility Model.
Send us feedback
To post feedback, submit feature ideas, or report bugs, use the Issues section of the GitHub repository.
GitHub repository
Visit our GitHub repository to download the templates and scripts for this quickstart, to post your comments, and to share your customizations with others.
 
