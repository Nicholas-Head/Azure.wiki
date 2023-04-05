![image](https://user-images.githubusercontent.com/129883775/230082094-e975782d-a878-47d9-9b89-94b862888c8e.png)
Overview:
This document describes the architecture and configuration of a multi-site Active Directory deployment that spans three sites, Site A, Site B and Azure Site. The deployment consists of four domain controllers, one in each of Site A and Site B, and two in Azure Site, with replication configured between them. In addition, internal DNS and Group Policy configurations are also part of the deployment.

Site A:
Site A consists of a VMware host that runs a single domain controller named SA-DC-01. This domain controller is running Windows Server 2019 with 1 NIC and 250 GB of storage attached to it. The domain controller has been configured with basic Microsoft settings for Sites and Services, with replication being configured to AZ-DC-01 and SA-DC-01. The domain controller has been configured with internal DNS and Group Policy settings.

Site B:
Site B consists of a VMware host that runs a single domain controller named SB-DC-01. This domain controller is similar to SA-DC-01 in Site A, with the same specifications and Microsoft settings for Sites and Services. Replication between SA-DC-01 and SB-dc-01.

Azure Site:
The Azure Site consists of two domain controllers, Az-DC-01 and Az-DC-02, with Az-DC-01 being the master domain controller with the Group Policies. Replication has been configured between Az-DC-01 and Az-DC-02, and between Az-DC-01 and SA-DC-01. The domain controllers have been configured with internal DNS and Group Policy settings.

VPN Connection:
There is a VPN connection from Site A to Azure Site that enables secure communication between the domain controllers at Site A and the domain controllers in Azure Site.

Conclusion:
This multi-site Active Directory deployment provides a reliable, secure and efficient method of managing and deploying services across multiple sites. By using Microsoft's Sites and Services, internal DNS, and Group Policy configurations, it is possible to maintain a consistent and reliable Active Directory infrastructure across the entire organization, while ensuring that data and services remain secure and accessible.