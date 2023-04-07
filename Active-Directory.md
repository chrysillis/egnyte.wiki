The scripts for Active Directory are intended to be deployed using Group Policy. You only need 1 policy to deploy both scripts.

1. Copy the 3 files to your SYSVOL scripts folder. The location on your domain controller is here: `C:\Windows\SYSVOL\sysvol\domain.local\scripts`
2. Replace domain.local with your local Active Directory domain name.
3. Rename the client-drives-generic.csv to client-drives.csv.
4. Create a new group policy object. Name is something like "Egnyte Drive Mapping" or "Network Drive Mapping". The label is up to you.
5. Edit the object and navigate to _Computer Configuration > Preferences > Windows Settings > Files_.
6. Right-click the empty space and select _New > File_.
7. Change action to Replace. For the Source files(s) enter `\\domain.local\SYSVOL\domain.local\scripts\client-drives.csv` making sure to replace the domain.local with your own AD domain.
8. For the Destination File enter `C:\Deploy\Egnyte\client-drives.csv` and then click OK to save changes.
9. Repeat steps 7 and 8 for each of the 3 files.
10. Next, navigate to _Computer Configuration > Preferences > Windows Settings > Folders_. Right-click in the empty space and select _New > Folder_.
11. Leave action alone as Update.
12. Input `C:\Deploy` for the Path then click OK to save.
13. Create another Folder and input `C:\Deploy\Egnyte` as the path then click OK to save.
14. Next, navigate to _Computer Configuration > Preferences > Control Panel Settings > Scheduled Tasks_.
15. Right-click the empty space and select _New > Scheduled Task (At least Windows 7)_
16. Leave action alone as Update. Enter the name "Deploy Egnyte" and the description "Deploys a script to map network drives using Egnyte."
17. Change user account to NT AUTHORITY\System. This will ensure the script runs as admin.
18. Change setting to Run whether user is logged on or not.
19. Go to the Triggers tab and create a new trigger.
20. Change Begin the task to At log on. Change setting to Any user. Click OK to save.
21. Go to the Actions tab. Create a new action.
22. Action is Start a program. For the program/script section enter: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
23. Under Add Arguments(optional) enter: `-NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -command "& C:\Deploy\Egnyte\Deploy-Egnyte.ps1"`
24. After saving the action go to the Conditions tab and uncheck any options that are checked.
25. Under the Settings tab, make sure "Allow task to be run on demand" is checked as well as "Run task as soon as possible".
26. Check "Stop task if it runs longer than" and select 1 hour.
27. Make sure "If the running task does not end" is checked as well.
28. Change the dropdown at the bottom to "Run a new instance in parallel".
29. Then save the scheduled task.
30. Most computers won't execute scripts automatically, so you'll likely need to add one more option to your Group Policy object.
31. Navigate to _Computer Configuration > Policies > Administrative Templates > Windows Components > Windows PowerShell_. Open "Turn on Script Execution".
32. Change the dropdown to "Allow local scripts and remote signed scripts". The first option to allow only signed scripts means most script won't run and the other option to allow any script is a security risk. It is possible to sign your scripts with an AD Certificate and have it be trusted by all domain computers, but any time you make any changes to the script it must be re-signed.
33. Deploy this script to the OU where the computers are located. Not the User's OU. These are all computer configurations.
34. Create security groups in Active Directory that correlate to each mapped drive located in your client-drives.csv file.
35. After users log off and reboot their computers, they will receive the new memberships and Group Policies. At login they might see a quick PowerShell window pop up. They should ignore it. All log files are generated and stored at `C:\Logs\Egnyte`. Look there if there are any issues.
