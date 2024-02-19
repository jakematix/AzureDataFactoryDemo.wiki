# Introduction
This is a demo how Terraform is used to create quite simple infrastructure for Azure Data Factory.

In the demo, Azure Data Factory is used to copy data from the CSV-file stored in the Blob in Azure Storage Account to SQL database. 

The Azure setup is described in the picture below. The setup imitates connection from On-premise network to Azure cloud. Storage account, SQL Server and Data Factory is accessed from the computer in "on-premise" network. Connection from the on-premise computer to Azure cloud is implemented as Point-to-Site connection to Virtual Network Gateway. 

On-premise computer needs Azure VPN Client installed as well as certificates. In the demo, the self-signed certificates are used. 

Storage Account and SQL Server are behind Private Endpoints and the public access is disabled. Private DNS Resolver is used to provide access to private IPs and to enable access for Storage Explorer and SQL Management Studio located in the on-premise computer.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/datafactorydemo.png)

# Preparations
The following preparation need to be done to play the demo.

## Service Principal for Terraform
Terraform expects own Service Principal to create the resources. Service Principal can be created by App Registration in Microsoft Entra ID. Write down the client secret when the App registration is completed. 

## Windows Environment Variables
The following Windows Environment variables are expected by the Terraform script.
* `$Env:TF_VAR_demo_sub_id`- Azure Subscription Id
* ``



