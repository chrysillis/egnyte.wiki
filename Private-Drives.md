In order to map Egnyte private drives it is necessary to add it as a separate function not controlled by the CSV file. This is because every private drive's path is unique based on the currently logged in user.

At the beginning of each mapping script is a variable for setting your client's Egnyte domain. The default is to map the Private drive to P. If you need a different drive letter than edit the personal mapping function to a different letter.

If you don't need the private drive mapped, then simply delete the call to the function at the bottom of the scripts and it will be skipped.