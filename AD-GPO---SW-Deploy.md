# Creating OU via powershell
* New-ADOrganizationalUnit can create new OUs
* Example: New-ADOrganizationalUnit -Name "Name of OU" -Path "Where you want to put it"

# Deleting OU via powershell
* Remove-AdObject -Identity "Identity of Object" 

# Moving Items to new OU
* Move-AdObject can move ad objects
* Example: Move-ADObject -Identity "Identity of object" -TargetPath "Where you want to put it"


# Searching Event Log using Powershell
* Get-EventLog can be used to search for event logs
Example: Get-EventLog -LogName System | Where-Object { $_.InstanceID -eq 301 }