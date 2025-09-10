# PowerShell cmdlets
`Cmdlets` are native PowerShell commands. They perform an action and typically return a Microsoft .NET object

PowerShell uses a Verb-Noun name pair to name cmdlets.
* The verb identifies the action that the cmdlet performs
* The noun identifies the resource on which the cmdlet performs its

## PowerShell cmdlet Properties 

`Properties` are members of the class that contain data. Different types of objects have different properties.
* Use `Get-Member` to get the properties of an object

The object Process returned from Get-Process cmdlet has a property called `ProcessName` which is a String type property.

## PowerShell cmdlet Methods 

A `method` is a set of instructions that specify an action you can perform on the object returned by the cmdlet.

Example: 
```
Get-Process | Get Member -MemberType Method
```
> Kill method for a Process Object returned by Get-Process cmdlet, terminates a process.


# Lab Part 1: Networking

```
# Get IPv4 Address from the Ethernet Interface 
(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).IPAddress
```

<img width="852" height="139" alt="image" src="https://github.com/user-attachments/assets/e9c0eaa7-4c4b-4787-b9d9-8e248612888b" />

***

```
# Get IPv4 PrefixLength from Ethernet Interface
((Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).PrefixLength
```

<img width="850" height="64" alt="image" src="https://github.com/user-attachments/assets/b671c1e7-faf2-4643-94f9-39c134fa24a8" />

***

```
# Show me what classes there is of Win32 library that starts with net
# Sort alphabetically
Get-WmiObject -Namespace "root\CIMV2" -List | Where-Object { $_.Name -ilike "Win32_Net*" } | Sort-Object Name
```

<img width="852" height="230" alt="image" src="https://github.com/user-attachments/assets/b2e3a5ef-0641-4fa5-8528-6de16ba59d00" />

***

```
# Get DHCP Server IP 
# Hide the table headers
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled = True" | select DHCPServer | Format-Table -HideTableHeaders
```
> `select` is a built in alias for `Select-Object`

<img width="1010" height="135" alt="image" src="https://github.com/user-attachments/assets/cb2829b5-eb8e-4ae3-a060-6bb6f12d7e63" />

***

```
# Get DNS Server IPs for Ethernet interface and only display the first one
(Get-DNSClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "*Ethernet*" }).ServerAddresses[0]
```

<img width="615" height="109" alt="image" src="https://github.com/user-attachments/assets/6a7ac2bc-9eff-43f1-8e06-d2d7ea698fdf" />

***

# Part-2 Directory Listings

List all the files in your working directory that has the extension ".ps1"  

[list_ps1_files.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week02/list_ps1_files.ps1)

<img width="469" height="133" alt="image" src="https://github.com/user-attachments/assets/d3cc2af2-873a-4c7f-9f82-b753b08e6a38" />


***

Create a folder called "outfolder" if it does not already exists

[outfolder_creation.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week02/outfolder_creation.ps1)

<img width="465" height="519" alt="image" src="https://github.com/user-attachments/assets/6832053c-69e9-4f8b-a562-ef2a3fc0e3f5" />

***

List all the files in your working directory that has the extension ".ps1" and save the results to out.csv file in "outfolder" directory

[save_list_ps1_files.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week02/save_list_ps1_files.ps1)

<img width="449" height="424" alt="image" src="https://github.com/user-attachments/assets/35b83b24-e925-49ee-9bcf-dad503acb636" />

***

# Without changing the directory (do your operations recursively without getting into the child directory), find every .csv file and change their extensions to .log. Then, recursively display all the files. 

[csv_to_log_recursive.ps1](https://github.com/savannahc502/SavC-TechJournal-SYS320/blob/main/week02/csv_to_log_recursive.ps1)

<img width="431" height="391" alt="image" src="https://github.com/user-attachments/assets/4f60d656-4df1-4ee4-8f47-cb08904b3b24" />
