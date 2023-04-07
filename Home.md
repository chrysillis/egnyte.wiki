Welcome to the Egnyte wiki!

1. If you are deploying to an Active Directory environment, you will need all of the files located in the Active Directory folder.
2. If you are deploying to an Intune environment, you will need all of the files located in the Intune folder.
3. Deploy Egnyte will need to be run as an administrator to set the firewall rules and install the application.
4. The different Mount Egnyte files will need to be run as the end user as they need to check the user's security group memberships to determine which drives they get.
5. The CSV file contains the path to the file, drive letter, Egnyte tenant domain, and which security group correlates with the drive.
6. You can use the same group multiple times if you want, but a security group is a requirement or the mapping will fail.