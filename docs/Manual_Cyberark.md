



# Cyberark
  
Module for connecting to CyberArk and managing passwords.  

*Read this in other languages: [English](Manual_Cyberark.md), [Português](Manual_Cyberark.pr.md), [Español](Manual_Cyberark.es.md)*
  
![banner](imgs/Banner_Cyberark.png)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  

## How to use this module

Before using the module, make sure you have access to the CyberArk Vault API and the permissions required for the operations you plan to perform. In Rocketbot Studio, start with **Configure Cyberark credentials** and provide the connection details. After configuring the connection, use the commands to manage safes and accounts or to retrieve and generate passwords, according to your permissions.


## Description of the commands

### Configure Cyberark credentials
  
Configure credentials to connect to the Cyberark API.
|Parameters|Description|example|
| --- | --- | --- |
|User|User to connect to the Cyberark API|User|
|Password|Password to connect to the Cyberark API|********|
|URL|URL of the Cyberark API|https://cyberark.example.com|
|Assign result to variable|Assign connection result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get all Safes
  
Get all Safes from the CyberArk Vault
|Parameters|Description|example|
| --- | --- | --- |
|Filter by name|Filter the result by the name of the Safe|name|
|Number of results|Maximum number of results that will be returned in the variable|25|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get Safe
  
Get information about a specific Safe in the Vault.
|Parameters|Description|example|
| --- | --- | --- |
|Safe ID|Safe URL ID|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Add Safe
  
Adds a new Safe to the Vault. The user must have Add Safes permissions in the Vault.
|Parameters|Description|example|
| --- | --- | --- |
|Safe Name|Name of the new Safe|SAFE-1|
|Safe Description|Description of the new Safe|Test Safe|
|Safe Location|Location of the new Safe. By default it is the root path.|//|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Update Safe
  
Update a single Safe in the Vault from CyberArk
|Parameters|Description|example|
| --- | --- | --- |
|Safe ID|Safe ID to update|123456|
|New Safe name|New name that will be assigned to the Safe|NEW-NAME|
|New Safe description|New description that will be assigned to the Safe|NEW-DESCRIPTION|
|New Safe location|New location that will be assigned to the Safe|//|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Delete Safe
  
Delete Safe from the Vault
|Parameters|Description|example|
| --- | --- | --- |
|Safe ID|Safe URL ID|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get all Accounts
  
Get a list of all the accounts in the Vault
|Parameters|Description|example|
| --- | --- | --- |
|Filter by name|Filter the result by the name of the account|name|
|Number of results|Maximum number of results that will be returned in the variable|25|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get Account
  
Get information about an account identified by its ID
|Parameters|Description|example|
| --- | --- | --- |
|Account ID|Account ID|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Add Account
  
Add a new privileged account or SSH key to the Vault
|Parameters|Description|example|
| --- | --- | --- |
|Account name|Name that will have the created account|Name|
|PlatformId|Platform identifier assigned to the account|WinServerLocal|
|Safe name|Name of the safe where the account will be located|SAFE-1|
|Secret type|Secret type that will be stored in the account|key|
|Secret|Secret that will be stored in the account|********|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Delete Account
  
Delete an account from the Vault
|Parameters|Description|example|
| --- | --- | --- |
|Account ID|Account ID that will be deleted|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Generate password
  
Generate a new password for an existing account. The password is generated according to the password policy defined in the target system.
|Parameters|Description|example|
| --- | --- | --- |
|Account ID|Account ID that will be deleted|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get password value
  
Retrieve the password or SSH key of an existing account that is identified by its Account ID.
|Parameters|Description|example|
| --- | --- | --- |
|Account ID|Account ID that will be deleted|123456|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get password from Central Credential Provider
  
Enable applications to retrieve secrets from the Central Credential Provider
|Parameters|Description|example|
| --- | --- | --- |
|Host|Server host|100.10.2|
|Port|Server port|22|
|AppID|Specifies the unique ID of the application issuing the password request.|BillingApp|
|Safe name|Specifies the name of the Safe where the password is stored.|SAFE-NAME|
|Folder|Specifies the folder where the password is stored.|BILLING|
|Object|Specifies the name of the password object to retrieve.|MonthlyBilling|
|User Name|Defines search criteria according to the assigned username account property.|user|
|Assign result to variable|Assign result to variable|result|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|
