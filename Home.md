Welcome to the Egnyte wiki!

1. If you are deploying to an Active Directory environment, you will need the following 3 files:
* [Deploy-Egnyte-AD.ps1](https://github.com/chrysillis/egnyte/blob/main/Deploy-Egnyte-AD.ps1)
* [Mount-Egnyte-AD.ps1](https://github.com/chrysillis/egnyte/blob/main/Mount-Egnyte-AD.ps1)
* [client-drives-generic.csv](https://github.com/chrysillis/egnyte/blob/main/client-drives-generic.csv)
2. If you are deploying to an Intune environment, you will need the following 3 files instead:
* [Deploy-Egnyte-Intune.ps1](https://github.com/chrysillis/egnyte/blob/main/Deploy-Egnyte-Intune.ps1)
* [Mount-Egnyte-Intune.ps1](https://github.com/chrysillis/egnyte/blob/main/Mount-Egnyte-Intune.ps1)
* [client-drives-generic.csv](https://github.com/chrysillis/egnyte/blob/main/client-drives-generic.csv)
3. Deploy-Egnyte.ps1 will need to be run as an administrator to set the firewall rules and install the application.
4. The different Mount-Egnyte files will need to be run as the end user as they need to check the user's security group memberships to determine which drives they get.
5. The CSV file contains the path to the file, drive letter, Egnyte tenant domain, and which security group correlates with the drive.
6. You can use the same group multiple times if you want, but a security group is a requirement or the mapping will fail.