# Introduction
This is a demo how Terraform is used to create quite simple infrastructure for Azure Data Factory.

In the demo, Azure Data Factory is used to copy data from the CSV-file stored in the Blob in Azure Storage Account to SQL database. 

The Azure setup is described in the picture below. The setup imitates connection from On-premise network to Azure cloud. Storage account, SQL Server and Data Factory is accessed from the computer in "on-premise" network. Connection from the on-premise computer to Azure cloud is implemented as Point-to-Site connection to Virtual Network Gateway. 

On-premise computer needs Azure VPN Client installed as well as certificates. In the demo, the self-signed certificates are used. 

Storage Account and SQL Server are behind Private Endpoints and the public access is disabled. DNS Private Resolver is used to provide access to private IP addresses and to enable access for Storage Explorer and SQL Management Studio located in the on-premise computer.

Note, that the "on-premise" network does not contain any DNS server. The conditional forwarding rules should be configured to forward traffic to DNS Private Resolver address, but in the demo this has been handled by adding the Inbound Endpoint address of the DNS Private Resolver as DNS address in Azure VPN Client configuration. There are instruction in this wiki, how it can be done. 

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
* `$Env:TF_VAR_sql_db_username` - SQL Server username (SA authentication is used in this demo. Password is generated in the process and stored to Azure Key Vault)

## User computer preparations
Since the user computer plays a role of computer in an on-premise network, the following preparations need to be done.

### Create self-signed certificates
The demo is using self-signed certificates, so you need to create them. You can follow e.g., these instructions to create the certificates [Create self-signed certificates using Windows PowerShell](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site#rootcert) or [Create self-signed certificates using OpenSSL](https://devopscube.com/create-self-signed-certificates-openssl/).

You need to store both certificates to the Windows certification store (User Certificates) using `certmgr`. If you are following the instructions above using Windows PowerShell, the script stores them as part of the certificate creation.

You need to store the Root Certificate locally as Base-64 Encoded X.509 cer-file. Here are the instructions how to do it [Export certificate CER-file](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site#cer). 

Open the CER-file e.g., in Notepad and copy the string without the header/footer lines and paste it in `vpn_client_configuration` which is part of the resource `azurerm_virtual_network_gateway` in [/VirtualNetworkGateway/main.tf](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/VirtualNetworkGateway/main.tf). Replace the content of `public_cert_data` with the content of the CER-file.

```terraform
vpn_client_configuration {
    address_space        = [var.p2s_address_pool]
    vpn_auth_types       = ["Certificate"]
    vpn_client_protocols = ["IkeV2", "OpenVPN"]

    root_certificate {
      name = "P2S-Root-CA"

      public_cert_data = <<EOF
MIIC5zCCAc+gAwIBAgIQcin1We2QLY5EH2Ysq/zzNjANBgkqhkiG9w0BAQsFADAW
MRQwEgYDVQQDDAtQMlNSb290Q2VydDAeFw0yNDAyMTExMTU4NDNaFw0yNjAyMTEx
MjA4MTJaMBYxFDASBgNVBAMMC1AyU1Jvb3RDZXJ0MIIBIjANBgkqhkiG9w0BAQEF
AAOCAQ8AMIIBCgKCAQEAxN8Z+JqDmKc9cN+kAuKI53DHfc1quX2WbuPFgpZyG/M0
++cP7wI1y82YA+rHKELM/WV2Kzj1e1MNyCL0/3T7T/P4NHNsBZGiwARpdUouPGgC
XuVrCpSE4N6HBv1PSazUX1SrvTi5KKc9LJYKNE6FYRXf5xO9eGlHzGzTt6et5zo1
6TiXS/QeEKUnFASOuj6laszHlh+8huyrk/XKwapxymydb+ceClG774ZagSVLLQBi
wV6zOn6+hRFvccebKnrlhDTXP/2uKSq0Fv+6QUC7G6UokDiUU0jLPT3nsTNez3dO
R6wfGCaHz/39VeErsFioN13E/t96CVra7fsT+z1pWQIDAQABozEwLzAOBgNVHQ8B
Af8EBAMCAgQwHQYDVR0OBBYEFPqTCOjpJSSPLJNiAr8h5FRtSnEAMA0GCSqGSIb3
DQEBCwUAA4IBAQCp8ytXdkIkbLymyRKzbakVIvaCOWtROGEFKzL+l+HMDquQJpm1
ol/oxXDgPINx7F/jNeqgGrc0kc23mPNIzt65od3TzwDtoW8EnQPQIJvD8BVeW4mv
w94PRhMfD4BPxxWFBMQdN05VSNMSWyPxyDApy6cnAtMQaGLdalO80Kgybjsx0aNr
1tObLViVVtjmnaPED40CUJDkL//0RHxfDHMk0gr4Jol4zse0seKPJjpt/UE8LxMY
Zi8aPvBLtnZ8/zM5aYhpxGPmnJ/Yhhm9bAF/J3WFgjIuV4c+HDXa0qZBsC6ZFSuG
OHOgIDrg8GtdNUWDm01SlG0h9kIGlhd1AahG
EOF

    }
  }
```

### Download VPN Client
The user computer needs VPN Client. In this demo, Azure VPN Client is used. The client can be downloaded and installed from Microsoft Store using this link [Azure VPN Client](https://apps.microsoft.com/detail/9NP355QT2SQB).

### Download and install the storage and SQL tools
In order to access the Storage Account and create blobs and files, you need to download and install Azure Storage Explorer. To access the SQL Server and create databases etc., you need to download and install SQL Server Management Studio (SMSS). Use the following links for installation:

[Azure Storage Explorer](https://azure.microsoft.com/en-us/products/storage/storage-explorer)<br>
[SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)

# Using the Terraform

Default Azure Region and demo environment names have been defined in `terraform.tfvars`. Default Azure Region is "East US" and environment name is "DataFactoryDemo".<br>
```terraform
env_name     = "DataFactoryDemo"
azure_region = "East US"
```
Variable `env_name` is used as the constructor in Azure resource names. E.g., the Resource Group name is constructed as `<env_name>RG` (like `DataFactoryDemoRG`). 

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

# Validating the results and afterwork
When the infrastructure has been created, open the Azure Portal and browse to the created Resource Group (like `DataFactoryDemoRG` by default). You should see something like this:

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/azure-resources-created.png)

Terraform script outputs the following data to the PowerShell command line

```powershell
Apply complete! Resources: 45 added, 0 changed, 0 destroyed.

Outputs:

dns_inbound_endpoint = tolist([
  {
    "private_ip_address" = "10.0.1.36"
    "private_ip_allocation_method" = "Dynamic"
    "subnet_id" = "/subscriptions/13e00d37-8978-4c95-ae1d-1b76f93d699a/resourceGroups/DataFactoryDemoRG/providers/Microsoft.Network/virtualNetworks/VNet/subnets/InboundDNS"
  },
])
keyvault_name = "DataFactoryDemo951cc395"
rg_name = "DataFactoryDemoRG"
sql_secret_key_connectionstring = "sqlconnectionstring"
sql_secret_key_pwd = "datafactorydemosqlpwd"
sql_server_name = "datafactorydemosqlserver"
storage_account_name = "datafactorydemoi1ktg"
storage_secret_key_connectionstring = "datafactorydemostorage"
PS C:\Git\AzureDataFactoryDemo> az keyvault list
[
  {
    "id": "/subscriptions/13e00d37-8978-4c95-ae1d-1b76f93d699a/resourceGroups/DataFactoryDemoRG/providers/Microsoft.KeyVault/vaults/DataFactoryDemo951cc395",
    "location": "eastus",
    "name": "DataFactoryDemo951cc395",
    "resourceGroup": "DataFactoryDemoRG",
    "tags": {},
    "type": "Microsoft.KeyVault/vaults"
  }
]
PS C:\Git\AzureDataFactoryDemo>
```
You will value of `dns_inbound_endpoint.private_ip_address` in the next phase when configuring Azure VPN Client.
If e.g., Storage Account connection string and SQL server password is needed, they are stored in Azure Key Vault and the secret names are in `sql_secret_key_connectionstring` and `sql_secret_key_pwd` respectively. Storage Account name, that is used when connecting in to account later using Azure Storage Explorer, can be seen as value of `storage_account_name`.

## Configure Azure VPN Client
You need to configure Azure VPN Client to access the Virtual Network. Since there are no DNS server in the "on-premise" network, the VPN Client needs to be configured with the address of DNS Private Resolver Inbound Endpoint as the workaround.

In Azure Portal navigate to Virtual Network Gateway named as `VNetGW` and select Point-to-Site configuration. Click "Download VPN Client". The client configuration is downloaded as the zip-file named `VNetGW.zip`.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/download-vpn-client.png)

Extract the script file and browse to the folder `\AzureVPN` and open the file named `azurevpnconfig.xml` using e.g., Visual Studio Code or Notepad or other favorite editor. 

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/azure-vpn-client-config.png)

Copy the value of output named `dns_inbound_endpoint` to the value of `dnsserver` in the XML-file (like address 10.0.1.36 in this exmaple) and save the file.

```xml
<clientconfig>
   <dnsservers>
      <dnsserver>10.0.1.36</dnsserver>
   </dnsservers>
</clientconfig>
```

Open Azure VPN Client and import the configuration.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/azure-vpn-client-import.png)

The configuration window is opened. In Client Authentication, select Authentication Type as "Certificate" and select the name of private self-signed certificate (that you created in step [Create self-signed certificates](https://github.com/jakematix/AzureDataFactoryDemo/wiki/Azure-Data-Factory-Demo-%E2%80%90-Infrastructure-creation-using-Terraform#create-self-signed-certificates)) - like in the example named as `P2SChildCert` and click "Save".

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/azure-vpn-client-setup.png)

Click "Connect" and after that the client should connect the Virtual Network Gateway and you should see the VPN IP Address (your computer IP address in virtual private network - like 172.16.201.2) and DNS Address that you earlier configured in the configuration XML-file (10.0.1.36).

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/azure-vpn-client-addresses.png)

Now you have a connection to the Azure Virtual Network from your "on-premise" computer.

## Check connection to the resources
You can check that you are able to connect to the resources in Virtual Network using the private IP addresses. Note, that the public access is disabled.

In the PowerShell connection, use `Get-NetIPConfiguration` command to get IP addresses.

```powershell
PS C:\Git\AzureDataFactoryDemo> Get-NetIPConfiguration
```
In the reply, you should see the Virtual Network connection from IP address space 172.16.201.0/24, like below:

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/vnet-in-ipconfig.png)

Use ping in the PowerShell session. You should be able to ping `<storage_account_name>.blob.core.windows.net` and `<sql_server_name>.database.windows.net` from your computer. You can see the storage account and SQL server names in the output provided by the Terraform script as values of `storage_account_name` and `sql_server_name` respectively. Virtual Network address space is 10.0.0.0/16, so you should be able to see something like below (Storage Account private IP address is 10.0.0.4) via the Private Endpoint (..privatelink.blob.core.windows.net).

```powershell
PS C:\Git\AzureDataFactoryDemo> ping datafactorydemohwfub.blob.core.windows.net

Pinging datafactorydemohwfub.privatelink.blob.core.windows.net [10.0.0.4] with 32 bytes of data:
```
Check that also SQL server is accessible using its private IP Address (10.0.0.5) in the example and shows "privatelink" indicating the Private Endpoint connection.

```powershell
PS C:\Git\AzureDataFactoryDemo> ping datafactorydemosqlserver.database.windows.net

Pinging datafactorydemosqlserver.privatelink.database.windows.net [10.0.0.5] with 32 bytes of data:
```

## Approval of the Managed Private Endpoints in Data Factory
Data Factory is using Managed Private Endpoints to connect to the resources. These needs to be manually approved in order to get them work correctly. 

In Azure Portal browse to the Private Link Center, click "Pending connections" and select all the connections in the list. Then click "Approve". It takes a couple of minutes to approve the connections.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/managed-pe-approvals.png)

# Playing with the demo
Now everything should be in place as infrastructure point of view. Let's do something with the demo.

## Connect to the Storage Account
Open Azure Storage Explorer (that you installed in the preparation phase) in the "on-premise" computer. Ensure, that the VPN Client is connected to the Virtual Network in Azure.

Get first Access Key of the Storage. In this demo you need to use Azure Portal and browse to Storage Account, select Access keys blade and copy the Key.<br>


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-access-key.png)

Open Azure Storage Explorer, select "Connect to Azure resources" and in Select Resource window select "Storage account or service" option.<br> 


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-connect.png)


In Select Connection Method tab check "Account name and key" option and click Next.<br>


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-connection-method.png)


In Select Connection Info tab, give some name to be displayed in the Storage Explorer, give the Storage Account name and Account key. Click Next.<br>


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-connection-info.png)


Now, go ahead and create a new blob and name it as "source".<br>


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-create-blob.png)


Next, upload `GlobalLandTemperatures.csv` that is located in the `.\data` folder in the Git repository.<br>


![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-upload-file.png)<br>

It takes couple of minutes to upload the file, but eventually the Storage Explorer shows that the file is in the Blob.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/storage-explorer-file-in-blob.png)<br>

## Connect to the SQL Server
You can connect to the SQL Server using SQL Server Management Studio (SMSS) that you installed in the preparations phase.

SQL Server is using plain SA authentication in this demo, so you need username and password. Username is in Windows Environment Variable `$Env:TF_VAR_sql_db_username`. Password is a random string that is generated by the Terraform script and stored in the Azure Key Vault as the secret. Name of the secret key is constructed using the environment name and string "sqlpwd". E.g., in this example the secret key name is `datafactorydemosqlpwd`.

You can get the password using Azure CLI (if it is installed in you PowerShell). 

```powershell
PS C:\Git\AzureDataFactoryDemo> az keyvault secret show --name datafactorydemo2sqlpwd  --vault-name DataFactoryDemo2cbc41b55
{
  "attributes": {
    "created": "2024-02-21T09:04:36+00:00",
    "enabled": true,
    "expires": null,
    "notBefore": null,
    "recoverableDays": 7,
    "recoveryLevel": "CustomizedRecoverable+Purgeable",
    "updated": "2024-02-21T09:04:36+00:00"
  },
  "contentType": "",
  "id": "https://datafactorydemo2cbc41b55.vault.azure.net/secrets/datafactorydemo2sqlpwd/7c6284bf471a49e29aebf405a0b14685",
  "kid": null,
  "managed": null,
  "name": "datafactorydemo2sqlpwd",
  "tags": {},
  "value": "c3fe565886ab78022d17c6c3055a3aSQ51"
}
```
Password is in `value`.

So, now you can open SQL Server Management Studio and login using SQL Authentication.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/sql-server-login.png)

Create a new SQL table using the SQL query in [.\configdata\table.sql](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/configdata/table.sql) located in the Git repository. Copy and paste the query in SQL Server Management Studio and click Execute.

![](https://github.com/jakematix/AzureDataFactoryDemo/blob/main/pictures/sql-server-table-creation.png)

























