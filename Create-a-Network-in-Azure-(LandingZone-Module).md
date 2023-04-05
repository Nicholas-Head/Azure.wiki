## Objective: 
The objective of this technical document is to provide step-by-step instructions for creating a new virtual network in Azure using PowerShell. This is for creating a network on your landing zone

## Prerequisites:

* An active Azure subscription
* PowerShell installed on your local machine
* Azure PowerShell module installed

## Steps:

1. Open PowerShell on your local machine.

2. Connect to your Azure account by running the following command and entering your credentials when prompted:

`Connect-AzAccount`

3. Create a new resource group for your virtual network by running the following command and specifying a name and location:

`$rgName = "rg-vnet-hub"`
`$location = "uksouth"`
`New-AzResourceGroup -Name $rgName -Location $location`

4. Define the parameters for your virtual network, including the name, address space, and DNS servers:


`$vnetName = "vnet1-hub"`
`$addressSpace = "10.0.0.0/20"`
`$dnsServers = "10.0.0.1", "10.0.0.2"`

5. Create the virtual network by running the following command, using the parameters defined in the previous step:


`$vnet = New-AzVirtualNetwork ``
  `-ResourceGroupName $rgName ``
  `-Location $location ``
  `-Name $vnetName ``
  `-AddressPrefix $addressSpace ``
  `-DnsServer $dnsServers`

6. Verify that the virtual network was created successfully by running the following command:


`$vnet`

## Conclusion
In this technical document, we have provided step-by-step instructions for creating a new virtual network in Azure using PowerShell. By following these instructions, you can quickly and easily create a virtual network with a defined address space and DNS servers.