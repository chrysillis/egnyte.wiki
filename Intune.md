1. You will need an Azure subscription before proceeding as well as Intune licenses.
2. Navigate to [https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/RegisteredApps).
3. Create a new App Registration. Label it something like "Egnyte Lookup".
4. Select single tenant for the first option and then click Register at the bottom.
5. Under the Overview of your new app, copy the Application (client) ID and save for later.
6. Go to Certificates & Secrets on the left. Then create a new Client Secret.
7. Label the secret something like "PowerShell" and set an expiration date. Eventually this secret will expire and will need to be renewed.
8. Copy the secret value and save it for later.
9. Next go to API permissions on the left and click Add a permission.
10. Choose Microsoft Graph and select the following permissions:
* Group.Read.All (Application)
* GroupMember.Read.All (Delegated)
* GroupMember.Read.All (Application)
* User.Read (Delegated)
* User.Read.All (Application)
11. Grant administrative consent for the organization.
12. Create a storage account if you don't already have one.
13. Create a new blob container in that storage account and label it something like "scripts".
14. You'll likely want to use either Hot or Cool depending on number of users in the organization. They will be connecting to this storage every time they login.
15. Select blob as the Public Access level. You need the data within to be publicly available for users to access it.
16. Once your blob container is setup, you'll want to prepare the files for upload.
17. Rename client-drives-generic.csv to client-drives.csv. Open Mount-Egnyte-Intune.ps1 and look for the location of the CSV file, the tenant domain name, and the AppID and AppSecret fields. Open Deploy-Egnyte.ps1 Change these fields in the script, and then upload all 3 files to the blob storage.
18. Once done, navigate to [https://endpoint.microsoft.com/#view/Microsoft_Intune_DeviceSettings/DevicesMenu/~/powershell](https://endpoint.microsoft.com/#view/Microsoft_Intune_DeviceSettings/DevicesMenu/~/powershell).
19. Create a new Windows 10 or later item. Label it something like "Deploy Egnyte".
20. Select the Deploy script and leave the other options unchecked.
21. Assign the script to your Egnyte users.
22. After the script is deployed, it creates a scheduled task to launch the mapping script on login.