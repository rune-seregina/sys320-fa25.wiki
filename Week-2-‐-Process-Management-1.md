**Objective:** <br></br>
Create basic PowerShell commands to perform tasks
***
**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)
* Technical Content
  * [1: Write a PowerShell script that lists every process for which ProcessName starts with C](#1-write-a-powershell-script-that-lists-every-process-for-which-processname-starts-with-c)
  * [2: Write a PowerShell script that lists every process for which the path does not include the string system32](#2-write-a-powershell-script-that-lists-every-process-for-which-the-path-does-not-include-the-string-system32)
  * [3: Write a PowerShell script that lists every stopped service, orders it alphabetically, and saves it to a csv file](#3-write-a-powershell-script-that-lists-every-stopped-service-orders-it-alphabetically-and-saves-it-to-a-csv-file)
  * [4: Write a PowerShell script that if an instance of it is not running already, it starts Google Chrome web browser and directs it to Champlain.edu, if an instance is already running, stops it](#4-write-a-powershell-script-that-if-an-instance-of-it-is-not-running-already-it-starts-google-chrome-web-browser-and-directs-it-to-champlainedu-if-an-instance-is-already-running-stops-it)

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
### Resources & Guides
* [PowerShell Notes](https://github.com/rune-seregina/sys320-fa25/wiki/Week-2-%E2%80%90-PowerShell-Notes)
* [Windows PowerShell Module Browser](https://learn.microsoft.com/en-us/powershell/module/?view=windowsserver2025-ps)
***
#### 1: Write a PowerShell script that lists every process for which ProcessName starts with C
* [ProcessNameStartingWithC.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week1PowerShellScripts/ProcessNameStartingWithC.ps1)
  * Script: `Get-Process | Where-Object { $_.Name -ilike "c*" }`
    * [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process?view=powershell-7.5) gets the processes that are running on the local computer
    * These results are pipelined into a `Where-Object` to extract the processes who's name is `c*` (basically, "c" followed by anything)
  * Output:
    * <img width="657" height="227" alt="image" src="https://github.com/user-attachments/assets/92221b4a-9719-41d2-b02e-86873a43eb61" />
#### 2: Write a PowerShell script that lists every process for which the path does not include the string "system32"
* [ProcessNameDoesNotIncludeSys32.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week1PowerShellScripts/ProcessNameDoesNotIncludeSys32.ps1)
  * Script: `Get-Process | Where-Object { $_.Name -notlike "*system32*" }`
    * Similarly to above, `Get-Process` is used to get the processes that are running on the local computer
    * This time, I used a  pipeline & `Where-Object` to extract the processes who's name is NOT like `*system32*` (excludes any name that has system32 anywhere in the name)
  * Output:
    * <img width="801" height="564" alt="image" src="https://github.com/user-attachments/assets/95939741-f4a9-417a-8262-8f383ce5de1d" />
#### 3: Write a PowerShell script that lists every stopped service, orders it alphabetically, and saves it to a csv file
* [ListsEveryStoppedServiceAlphabetically.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week1PowerShellScripts/ListsEveryStoppedServiceAlphabetically.ps1)
  * Script: `$stoppedServices = Get-Service | 
    Where-Object { $_.Status -eq "Stopped" } | 
    Select-Object -Property Name | 
    Sort-Object -Property Name |  
    Export-Csv -Path "C:\Users\champuser\Desktop\services.csv"`
    * `$stoppedServices` is a variable to hold stopped services. Looking back I think this command works perfectly fine without an assigned variable but oh well.
    * [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-7.5) gets services on a computer
    * First pipeline: Only select services who's status equals `Stopped` using `Where-Object`
    * Second pipeline: [Select-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object?view=powershell-7.5) allows the user to select and display certain properties of objects. In this case I want to show the property `Name`.
    * Third pipeline: [Sort-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/sort-object?view=powershell-7.5) sorts objects) sorts objects by certain properties, in this case name (alphabetically)
    * Fourth pipeline: Now that all the objects are formatted to just include their names and be sorted in alphabetical order, I exported the results into a .csv file using `Export-Csv` into a specified file path.
  * Output:
    * <img width="516" height="415" alt="image" src="https://github.com/user-attachments/assets/b8f2d4dc-08b8-468a-a05c-306402fddd26" />
#### 4: Write a PowerShell script that if an instance of it is not running already, it starts Google Chrome web browser and directs it to Champlain.edu, if an instance is already running, stops it
* [ChromeInstance.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week1PowerShellScripts/ChromeInstance.ps1)
  * Script: `$chrome = (Get-Process | Where-Object { $_.Name -ilike "*chrome*" }).Name
    if (-not $chrome) {
        Start-Process "chrome" "https://champlain.edu" 
        Write-Host "Opening Chrome..." 
        }
    else  {
        Stop-Process -Name "chrome" 
        Write-Host "Stopping Chrome..."
        }`
    * `$chrome` variable will hold the object of the name of the chrome process IF the chrome process is running and will remain empty if the chrome process is not running
      * Getting the contents of this variable involved using `Get-Process` and piping it into a `Where-Object` to only select object(s) that include chrome in the name (aka no objects if chrome is not running), and then extracting only the name of the object(s)
     * using `if`, IF the $chrome variable is empty, run the following
       * [Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-7.5) will start chrome and open chamaplain.edu using my syntax
       * Also added a `Write-Host` note to show on the terminal that it detected that Chrome needed to be opened.
    * using `else`, so if `$chrome` contains anything, the script will run to stop chrome:
      * [Stop-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/stop-process?view=powershell-7.5) will stop any process(es) with the name "chrome"
      *  Also added a `Write-Host` note to show on the terminal that it detected that Chrome needed to be stopped.
  * Output:
    * <img width="930" height="674" alt="image" src="https://github.com/user-attachments/assets/1d1d9163-ad82-448d-9317-760371fed8f0" />
    * <img width="44" height="46" alt="image" src="https://github.com/user-attachments/assets/3bbfa07e-c069-4991-88aa-aa5cf7b529dd" />
    * <img width="610" height="477" alt="image" src="https://github.com/user-attachments/assets/eb03d110-c825-4c00-9154-dbf5cce664cc" />
    * <img width="649" height="220" alt="image" src="https://github.com/user-attachments/assets/919d7f8f-22c0-4e4c-8a7c-b44596afdf9e" />

***
#### Troubleshooting
* I didn't have any major troubleshooting during this lab, just some tweaking throughout every command to find what syntax works for the task at hand.
***
#### **Reflection** <br></br>
Trying to write simple PowerShell scripts from scratch was very good and much needed practice. Same with the PowerShell Week 2 lab, definitely helped with some of those PowerShell fundementals!



