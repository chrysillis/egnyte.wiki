The scripts for Intune are intended to be deployed using Microsoft's MDM tool Intune.
1. You will need an Azure subscription before proceeding as well as Intune licenses.
3. Create security groups in Azure Active Directory that correspond to each drive you wish to map.
4. Copy the Object ID of each group you created and save for later.
5. Edit the Client-Drives-Intune.csv file with the list of drives you wish to map, inputting the Object ID of each group under the Group ID column.
6. Navigate to [https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps).
7. Create a new App Registration. Label it something like "Egnyte Lookup".
8. Select single tenant for the first option and then click Register at the bottom.
9. Under the Overview of your new app, copy the Application (client) ID and save for later.
10. Go to Certificates & Secrets on the left. Then create a new Client Secret.
11. Label the secret something like "PowerShell" and set an expiration date. Eventually this secret will expire and will need to be renewed.
12. Copy the secret value and save it for later.
13. Next go to API permissions on the left and click Add a permission.
14. Choose Microsoft Graph and select the following permissions:
* Group.Read.All (Application)
* GroupMember.Read.All (Delegated)
* GroupMember.Read.All (Application)
* User.Read (Delegated)
* User.Read.All (Application)
15. Grant administrative consent for the organization.
16. Create a storage account if you don't already have one.
17. Create a new blob container in that storage account and label it something like "scripts".
18. You'll likely want to use either Hot or Cool depending on number of users in the organization. They will be connecting to this storage every time they login.
19. Select blob as the Public Access level. You need the data within to be publicly available for users to access it.
20. Once your blob container is setup, you'll want to prepare the files for upload.
21. Rename client-drives-generic.csv to client-drives.csv. Open Mount-Egnyte-Intune.ps1 and look for the location of the CSV file, the tenant domain name, and the AppID and AppSecret fields. Open Deploy-Egnyte.ps1 Change these fields in the script, and then upload all 3 files to the blob storage.
22. Once done, navigate to [https://endpoint.microsoft.com/#view/Microsoft_Intune_DeviceSettings/DevicesMenu/~/powershell](https://endpoint.microsoft.com/#view/Microsoft_Intune_DeviceSettings/DevicesMenu/~/powershell).
23. Create a new Windows 10 or later item. Label it something like "Deploy Egnyte".
24. Select the Deploy script and leave the other options unchecked.
25. Assign the script to your Egnyte users.
26. After the script is deployed, it creates a scheduled task to launch the mapping script on login.