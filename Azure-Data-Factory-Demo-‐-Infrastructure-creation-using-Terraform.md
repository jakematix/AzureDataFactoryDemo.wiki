# Introduction
This is a demo how Terraform is used to create quite simple infrastructure for Azure Data Factory.

In the demo, Azure Data Factory is used to copy data from the CSV-file stored in the Blob in Azure Storage Account to SQL database. 

The Azure setup is described in the picture below. The setup imitates connection from On-premise network to Azure cloud. Storage account, SQL Server and Data Factory is accessed from the computer in "on-premise" network. Connection from the on-premise computer to Azure cloud is implemented as Point-to-Site connection to Virtual Network Gateway. 

On-premise computer needs Azure VPN Client installed as well as certificates. In the demo, the self-signed certificates are used. 

Storage Account and SQL Server are behind Private Endpoints and the public access is disabled. DNS Private Resolver is used to provide access to private IP addresses and to enable access for Storage Explorer and SQL Management Studio located in the on-premise computer.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/datafactorydemo.png)

# Preparations
The following preparation needs to be done to play the demo. You need to have a valid Azure account subscription. Follow these instructions to create an Azure account [Azure account](https://azure.microsoft.com/en-us/free).

## Install Terraform
In order to play the demo, you need to install Terraform in your computer using these instructions [Install Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli).

## Clone the repository
Clone the repository to your computer from [github.com/jakematix/AzureDataFactoryDemo](https://github.com/jakematix/AzureDataFactoryDemo.git).

## Service Principal for Terraform
Terraform expects own Service Principal to create the resources. Service Principal can be created by App Registration in Microsoft Entra ID. Write down the client secret when the App registration is completed. 

## Windows Environment Variables
The following Windows Environment variables are expected by the Terraform script.
* `$Env:TF_VAR_demo_sub_id`- Azure Subscription Id
* `$Env:TF_VAR_demo_client_id` - Service Principal Client id
* `$Env:TF_VAR_demo_object_id` - Service Principal Object id
* `$Env:TF_VAR_demo_tenant_id` - Service Principal Tenant id
* `$Env:TF_VAR_demo_client_secret` - Service Principal Client secret (can be seen in app registration phase)
* `$Env:TF_VAR_sql_db_username` - SQL Server username (SA authentication is used in this demo. Password is generated in the process and stored to Azure Key Vault

## User computer preparations
Since the user computer plays a role of computer in an on-premise network, the following preparations need to be done.

### Create self-signed certificates
The demo is using self-signed certificates, so you need to create them. You can follow e.g., these instructions to create the certificates [Create self-signed certificates using Windows PowerShell](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site#rootcert) or [Create self-signed certificates using OpenSSL](https://devopscube.com/create-self-signed-certificates-openssl/).

You need to store both certificates to the Windows certification store (User Certificates) using `certmgr`. If you are following the instructions above using Windows PowerShell, the script stores them as part of the certificate creation.

You need to store the Root Certificate locally as Base-64 Encoded X.509 cer-file. Here are the instructions how to do it [Export certificate CER-file](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site#cer). 

Open the CER-file e.g., in Notepad and copy the string without the header/footer lines and paste it in `vpn_client_configuration` which is part of the resource `azurerm_virtual_network_gateway` in [/VirtualNetworkGateway/main.tf](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/VirtualNetworkGateway/main.tf)

### Download VPN Client
The user computer needs VPN Client. In this demo, Azure VPN Client is used. The client can be downloaded and installed from Microsoft Store using this link [Azure VPN Client](https://apps.microsoft.com/detail/9NP355QT2SQB).


# Using the Terraform

Default Azure Region and demo environment names have been defined in `terraform.tfvars`. Default Azure Region is "East US" and environment name is "DataFactoryDemo".<br>
```terraform
env_name     = "DataFactoryDemo"
azure_region = "East US"
```


After installation and preparations described in the previous chapter, open Windows PowerShell and browse to the folder where you cloned the repository. In the command line, execute<br>
```powershell
PS C:\Git\AzureDataFactoryDemo> terraform init
```

When the initialization is completed, create Terraform plan to check that all things are set correctly.<br>
```powershell
PS C:\Git\AzureDataFactoryDemo> terraform plan -out=tfplan
```

If you do not get any error messages, proceed to apply the script.<br>
```powershell
PS C:\Git\AzureDataFactoryDemo> terraform apply tfplan
```

It can take up to 30 minutes to create the infrastructure. Virtual Network Gateway and Private Endpoint creations take lots of time.

# Validating the results
When the infrastructure has been created, open the Azure Portal












