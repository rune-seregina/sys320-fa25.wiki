**Objective:**
Complete the commands to obtain the results given.
***
**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)
* Technical Content
  * [Part 1: Networking](#part-1-networking)
    * [Get IPv4 Address from Ethernet Interface](#get-ipv4-address-from-ethernet-interface)
    * [Get IPv4 PrefixLength from Ethernet Interface](#get-ipv4-prefixlength-from-ethernet-interface)
    * [Show me what classes there is of Win32 library that starts with net alphabetically](#show-me-what-classes-there-is-of-win32-library-that-starts-with-net-alphabetically)
    * [Get DHCP Server IP hide table headers](#get-dhcp-server-ip-hide-table-headers)
    * [Get DNS Server IPs for Ethernet interface and only display the first one](#get-dns-server-ips-for-ethernet-interface-and-only-display-the-first-one)
  * [Part 2: Directory Listings](#part-2-directory)
    * [List all the files in directory with .ps1 files](#list-all-the-files-in-directory-with-ps1-files)
    * [Create a folder called "outfolder" if it does not already exist](#create-a-folder-called-outfolder-if-it-does-not-already-exist)
    * [List all the files in your directory with .ps1 files and save results to out.csv in outfolder directory](#list-all-the-files-in-your-directory-with-ps1-files-and-save-results-to-outcsv-in-outfolder-directory)
    * [Recursively find every .csv file and change the extension to .log, recursively display all files](#recursively-find-every-csv-file-and-change-the-extension-to-log-recursively-display-all-files)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
### Resources & Guides
* [PowerShell Notes](https://github.com/rune-seregina/sys320-fa25/wiki/Week-2-%E2%80%90-PowerShell-Notes)
* [Windows PowerShell Module Browser](https://learn.microsoft.com/en-us/powershell/module/?view=windowsserver2025-ps)
***
## **THESE SCREENSHOTS ARE KINDA WONKY BUT YOU CAN FIND ALL MY COMMANDS [HERE](https://github.com/rune-seregina/sys320-fa25/blob/main/PowerShell-Lab-1.ps1)** <br></br>
#### Part 1: Networking
* #### Get IPv4 Address from Ethernet Interface
  * <img width="706" height="143" alt="{5DA18807-BC82-4640-B8D3-5D19164AC537}" src="https://github.com/user-attachments/assets/b26d0077-e6f8-4ec8-b5af-9eedc7105ddd" />

    * [Get-NetIPAddress](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress?view=windowsserver2025-ps) gets entire IP address configuration without parameters
    * [-AddressFamily -IPv4](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress?view=windowsserver2025-ps#-addressfamily) is a parameter of `Get-NetIPAddress` that accepts either IPv4 or IPv6 as values to specify which address to display
    * I piped the IPv4 address into the [Where-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object?view=powershell-7.5) cmdlet
    * `$_.` is an automatic variable representing each object that's passed to the Where-Object cmdlet
    * [InterFaceAlias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/where-object?view=powershell-7.5) is another `Get-NetIPAddress` parameter, allowing the user to specify a string that matches an interface name that they want to display. 
    * `$_.InterfaceAlias -ilike "Ethernet"` extracts only the object(s) whos InterFaceAlias is Ethernet
    *  I applied the [member-access operator (.)]( https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators?view=powershell-7.5#member-access-operator-)
    * I specified that I wanted to access the property of the object called "IPAddress"
    * This returns the IPv4 address from the Ethernet Interface, 10.0.17.21
* #### Get IPv4 PrefixLength from Ethernet Interface
  * <img width="824" height="312" alt="{82CF09AF-D816-4CAF-8846-176CD7E77487}" src="https://github.com/user-attachments/assets/2c6c1428-29b1-43fb-ba30-6a95a69ab504" />
  
  * I took the same syntax of my last command, the object that is the IPv4 address of the Ethernet Interface using `(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -ilike "Ethernet" })`
  * I modified my member access oporater to access the property of the object called "PrefixLength"
  * The command returned "24", the prefix length of my object.
* #### Show me what classes there is of Win32 library that starts with net alphabetically
  * <img width="880" height="349" alt="{552B0D11-66E7-4291-97D3-074339ACA4EA}" src="https://github.com/user-attachments/assets/4bdce970-4f1d-4891-ba8b-42fb9a66c40c" />
  * [Get-WmiObject](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-wmiobject?view=powershell-5.1) retrieves a list of all Windows Management Instrumentation (WMI) classes available.
  * [-List](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-wmiobject?view=powershell-5.1#-list) means that the command will list all wmi objects in the namespace, root/CIMV2 namespace by default
  * Using `Where-Object` and `$_.` again to filter class names
  * `Name -ilike "Win32_Net` to specify I only want names beginning with "Win32_net"
  * [Sort-Object](https://learn.microsoft.com/en-us/powershell/scripting/samples/sorting-objects?view=powershell-7.5) sorts the remaining results alphabetically
* #### Get DHCP Server IP hide table headers
  * <img width="880" height="349" alt="{552B0D11-66E7-4291-97D3-074339ACA4EA}" src="https://github.com/user-attachments/assets/4bdce970-4f1d-4891-ba8b-42fb9a66c40c" />
  * [Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance?view=powershell-7.5) "CIM" stands for Common Information Model, defines how managed elements such as hardware, software, and services are represented. We are getting the CIM instance of the default selection, which is ClassNameComputerSet
  * [Win32_NetworkAdapterConfiguration](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapterconfiguration), a specific WMI class for attributes and behaviors of a network adapter
  * `-Filter "DHCPEnabled=$true"` narrows down results to adapters with DHCP enabled
  * `select DHCPServer` extracts only the property DHCPServer from the returned object(s)
  * `Format-Table -HideTableHeaders displays the DHCP server address in a table without showing column headers.`
  * `This returns the DHCP server IP address currently assigned to the system.`
* #### Get DNS Server IPs for Ethernet interface and only display the first one
  * <img width="838" height="135" alt="{E8839C52-EA96-4757-8E41-15FD7EDB84F0}" src="https://github.com/user-attachments/assets/e8c901c2-d1d3-4397-a393-2ea84ca7d705" />
  * [Get-DnsClient](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclient?view=windowsserver2025-ps) gets DNS configuration details of network interfaces, ServerAddress is specifically the DNS server address of specified interface(s)
  * The pipeline filters results using Where-Object.
  * `$_ .InterfaceAlias -ilike "Ethernet"` extracts only the DNS information for the Ethernet adapter.
  * `.ServerAddresses` accesses the list of DNS server IPs assigned
  * `[0]` selects the first address in the list of arrays, because arrays in PowerShell start at the index "0"
  * This returns only the first DNS server IP configured for the Ethernet interface
#### Part 2: Directory Listings
* #### List all the files in directory with .ps1 files
  * <img width="419" height="249" alt="image" src="https://github.com/user-attachments/assets/e782add3-1075-4353-a888-5be1d170740f" />
  * cd C:\Users\champuser\psscripts changes the working directory to a folder with 2 scripts (script1.ps1, script2.ps1)
  * $files = (Get-ChildItem) saves a list of files in that directory to a variable
    * [Get-ChildItem](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem?view=powershell-7.5) gets the items in one or more specified locations
  * then I iterate through the $files array in a for loop:
    * `if ($files[$j].Name -ilike "*ps1")` checks if the filename ends with "ps1"
    * `Write-Host $files[$j].Name` prints matching file names to the console.
    * `This lists only .ps1 script files in the chosen directory`
* #### Create a folder called "outfolder" if it does not already exist
  * <img width="492" height="422" alt="image" src="https://github.com/user-attachments/assets/99958370-6bf7-4b41-9c27-cfa660b4eb60" />
  * <img width="478" height="148" alt="image" src="https://github.com/user-attachments/assets/28b9c93f-2581-461c-8181-b8b1e4f1f6bb" />
  * [$PSScriptRoot](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-7.5#psscriptroot)
  * I assigned the `folderPath` variable to the path `$PSScriptRoot\outfolder`
  * [Test-Path](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-path?view=powershell-7.5) is used to determine whether all elements of a path exist.
  * Using an `if` statement, I test whether `Test-Path` returns true or false. If it returns `True`, I use `Write-Path "Folder Already Exists"` to confirm that the path already exists.
  * Using `else`, the following will run if the `Test-Path` returns `False`:
    * [New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item?view=powershell-7.5) creates a new item. I use [-ItemType Directory](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item?view=powershell-7.5) and specify the path using my variable to create the outfolder directory.
* #### List all the files in your directory with .ps1 files and save results to out.csv in outfolder directory
  * <img width="608" height="99" alt="image" src="https://github.com/user-attachments/assets/4a4ee635-45e2-4bdb-b564-d70db75e1a1b" />
  * `cd C:\Users\champuser\psscripts` sets the current directory
  * `$files = (Get-ChildItem)` retrieves a list of files in the directory
  * `$folderPath = "$PSScriptRoot/outfolder/"` sets the output folder path
  * `$filePath = Join-Path $folderPath "out.csv"` builds the full output file path
  * `$files | Where-Object { $_.Extension -eq ".ps1" }` filters only .ps1 files using the `Extension` property
  * [Export-Csv -Path $filePath](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-csv?view=powershell-7.5) saves the filtered results into a CSV file
  * This creates out.csv in the outfolder, containing a list of .ps1 files
* #### Recursively find every .csv file and change the extension to .log, recursively display all files
  * <img width="847" height="292" alt="image" src="https://github.com/user-attachments/assets/56b96627-4f53-4ed8-91d5-3087d5a1562e" />
  * After copying the files into `C:\Users\champuser\Desktop`, I changed into this directory to perform my recursive search
  * `$files = Get-ChildItem -Recurse -File` gets all the files recursively (including all sub directories)
  * I pipeline the contents of the $files variable into an operation called [Rename-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/rename-item?view=powershell-7.5) 
  * `Rename-Item -NewName { $_.Name -replace '.csv', '.log' }` iterates through files, finds any who's Name has ".csv" and replaces it with ".log"
  * Now that the items are renamed, `Get-ChildItem -Recurse -File` displays the new files and their names in the directory.
***
#### Troubleshooting
* Getting the IPv4 address from "Ethernet0" didn't work because the interface was set to "Ethernet" for whatever reason. I probably could've figured this out on my own but this was my first time extensively touching PowerShell so I got help from another person :)
* As seen in the closest screenshot, I had some issues with $PSScriptroot working recursively as my script root was C:\, so it was trying to iterate through my entire system which was both incredibly time consuming and throwing errors. I fixed this by using the `Copy-Item` command to copy the contents of PSScript root (recursively) to `C:\Users\champuser\Desktop`.
***
#### **Reflection**
This lab made me a little more confident in my PowerShell skills as I never actually learned the offical terms for objects, properties, and methods. It is still quite verbose and complicated in a way that I'm not used to but I'm at least a bit more familiar with syntax.