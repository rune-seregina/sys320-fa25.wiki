Objective: <br></br>
In this activity, we will learn about Scheduled Email Reports in practice.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Intro & Set-up](#intro-set-up)
  - [Code: Part 1](#code-part-1)
  - [Deliverable-1: Screenshot of your script running with option-1, option-2, and option-3.](#deliverable-1-screenshot-of-your-script-running-with-option-1-option-2-and-option-3)
  - [Code: Part 2](#code-part-2)
  - [Deliverable-2: A screenshot of the email you received.](#deliverable-2-a-screenshot-of-the-email-you-received)
  - [Code: Part 3](#code-part-3)
  - [Deliverable 3: You need to get 2 emails. 1st at the moment of running the script.](#you-need-to-get-2-emails-1st-at-the-moment-of-running-the-script)
- Conclusion
  - [Troubleshooting](#troubleshooting)
---
#### Access Scripts for this Lab
* [/Week7ScheduledTasks](https://github.com/rune-seregina/sys320-fa25/tree/main/Week7ScheduledTasks)
  * [Main.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/Main.ps1)
  * [configMain.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/configMain.ps1)
  * [configFunctions.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/configFunctions.ps1)
  * [Email.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/Email.ps1)
  * [Scheduler.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/Scheduler.ps1]
  * [configuration.txt](https://github.com/rune-seregina/sys320-fa25/blob/main/Week7ScheduledTasks/configuration.txt)
---
#### Intro & Set-up
* A. Configuration Management
  * We will have a configuration file called configuration.txt
  * There will be 2 entries in this file:
    1)  Number of days for which the logs will be evaluated
    2)  The automated execution time of the string
    * e.g. if the execution time is  1:12 PM , it will indicate that the script will be automatically run at 1:12 PM everyday.
* B) Write a PowerShell script called Configuration.ps1. This script will provide a menu with 3 options.
  * Option-1: Show configuration (configuration should be displayed as pscustomobject)
  * Option-2: Change configuration
    * This option will ask the user for new configuration and replace the old configuration with new
  * Option-3: Exit (to exit the menu)
  * You are responsible for input filtering. 
    * The days should be taken only as digits. 
    * The execution time should only be taken in the format: digit:digitdigit AM/PM
    * Menu should not except any input other than 1, 2, or 3
  * Display the proper messages to the users
    * There will be 3 functions in your script
      * readConfiguration
      * changeConfiguration
      * configurationMenu
#### Code: Part 1
* configMain.ps1
  * joins with configFunctions.ps1
  * runs configurationMenu function
* configurationMenu
  * presents the user with 3 options using `Write-Host $Prompt` similar to [Turn To Menu](https://github.com/rune-seregina/sys320-fa25/wiki/Week-6-%E2%80%90-Turn-To-Menu#menu-input)
  * choice 1: shows current figuration by running readConfiguration
  * choice 2:
    * `$daysToChange = Read-Host -Prompt "Enter the number of days for which the logs will be obtained"`
      * ask the user to input a number for the new number of days
      * [filters to make sure the user enters a valid number](https://github.com/rune-seregina/sys320-fa25/wiki/Week-6-%E2%80%90-Local-User-Management-Menu#test-the-flow-inputs-validation-return-of-results)
    * `$timeToChange = Read-Host -Prompt "Enter the daily execution time of the script (format: 12:00 PM)"`
      *  ask the user to input a number for the new time of daily script execution. specifics format
    * $timeRegex = '^(0?[1-9]|1[0-2]):[0-5][0-9]\s?(AM|PM)$'
      * saves regex format that time needs to match to compare user input. compares user input in next line. if regex is not matched, [continue](#troubleshooting)
    * runs changeConfiguration with verified user input for `$daysToChange` and `TimetoChange`
  * choice 3: verify quitting and break loop
* readConfiguration
  * `$config = Get-Content -Path C:\Users\champuser\Desktop\ScheduledTasks\configuration.txt`
    * save the current contents of configuration.txt in `$config`
  * `$configTable += [pscustomobject]@{ "Days" = $config[0]; "ExecutionTime" = $config[1]; }`
    * creates pcustomobject for storing days and execution time to print to the user
* changeConfiguration
  * takes user input `$daysToChange` and `$timeToChange` to put the new content into configuration.txt
#### Deliverable-1: Screenshot of your script running with option-1, option-2, and option-3.
  * <img width="371" height="477" alt="{4F6BF0FD-8AFB-4EAB-A416-33B68621DCA1}" src="https://github.com/user-attachments/assets/3fe60a08-a982-4dcd-8517-e68951b0db6f" />

#### Code: Part 2
* Email.ps1
  * `$From = "rune.seregina@mymail.champlain.edu"`
    * set variable `$From` to my email address
  * `$To = "rune.seregina@mymail.champlain.edu"`
    * set variable `$To to my email address
  * `$Subject = "Suspicious Activity"`
    * set variable `$Subject` to suspicious activity
  * `$Password = "redacted" | ConvertTo-SecureString -AsPlainText -Force`
    * I generated a password from [here](https://security.google.com/settings/security/apppasswords) and used it after converting it to a secure string
  * `$Credential = New-Object -TypeName System.Management.Automation.PSCredential -ArgumentList $From, $Password`
    * creates an instance of a .NET Framework or COM object using arguments `$From` and `$Password`
  * `Send-MailMessage -From $From -To $To -Subject $Subject -Body $Body -SmtpServer "smtp.gmail.com" -port 587 -UseSsl -Credential $Credential`
    * sends an email using all the given arguments to my email address
  * # SendAlertEmail "Body of Email"
    * used to test, check that an email is sent to my email with the given subject name and body
#### Deliverable-2: A screenshot of the email you received.
* <img width="379" height="179" alt="{3544DB42-0A19-47BD-A556-35CD70A67AA5}" src="https://github.com/user-attachments/assets/b971f6d2-6705-4cde-9a53-33e74e701796" />

#### Code: Part 3
* Scheduler.ps1
  * ChooseTimeToRun
    * `$scheduledTasks = Get-ScheduledTask | Where-Object { $_.TaskName -ilike "myTask" }`
      * make sure myTask doesn't already exist
    * `if($scheduledTasks -ne $null) { Write-Host "The task already exists." | Out-String 
      * if task exists, tell the user and...
      * `DisableAutoRun }`
        * run DisableAutoRun function which will delete the task
    * `Write-Host "Creating new task." | Out-String`
      * tell the user that the new task is being created
    * `$action = New-ScheduledTaskAction -Execute "powershell.exe" -argument "-File 
"C:\Users\champuser\Desktop\ScheduledTasks\Main.ps1""`
      * [New-ScheduledTaskAction](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/new-scheduledtaskaction?view=windowsserver2025-ps) creates a task. We want to execute using powershell.exe and execute the specified file (main.ps1)
    * `$trigger = New-ScheduledTaskTrigger -Daily -At $Time`
      * set the trigger to be daily at the user set time
    * `$principal = New-ScheduledTaskPrincipal -UserId 'champuser' -RunLevel Highest`
      * set the principle to be user champuser with the highest run level
    * `$settings = New-ScheduledTaskSettingsSet -RunOnlyIfNetworkAvailable -WakeToRun`
      * set some settings
    * `$task = New-ScheduledTask -Action $action -Principal $principal -Trigger $trigger -Settings $settings`
      * apply all settings to new-scheduledtask
    * `Register-ScheduledTask 'myTask' -InputObject $task`
      * register the task as "myTask"
    * `Get-ScheduledTask | Where-Object { $_.TaskName -ilike "myTask" }`
      * make sure it successfully created and print it to the user
  * DisableAutoRun
    * `$scheduledTasks = Get-ScheduledTask | Where-Object { $_.TaskName -ilike "myTask" }`
      * check if myTask already exists
    * `if($scheduledTasks -ne $null){ Write-Host "Unregistering the task..." | Out-String`
      * if task exists, print to the user that the task is being unregistered
      * `Unregister-ScheduledTask -TaskName 'myTask' -Confirm:$false }`
      * unregister the task
    * `else{ Write-Host "The task is not registered." | Out-String }`
      * if myTask does not exist, print to the user that the task is not registered
* #### Deliverable 3: You need to get 2 emails. 1st at the moment of running the script.
  * <img width="345" height="180" alt="{3FBB072A-121F-4CAE-8816-52C1C84BE541}" src="https://github.com/user-attachments/assets/88adb542-1b9b-4603-800c-53304b90ccfa" />
  * Scheduled email:
    * <img width="398" height="73" alt="image" src="https://github.com/user-attachments/assets/83b8bf8c-2ef9-4a5f-924c-bf8740d37738" />
    * <img width="664" height="180" alt="image" src="https://github.com/user-attachments/assets/de23fd44-6601-4efd-a8b8-c324636bc626" />

#### Troubleshooting:
* "continue" functions don't work when a menu is called from another function
  * in configurationsMenu, I wanted to use "continue" as a way to re-prompt the user to type in a valid input when they did not type a valid input the first time. However, using `continue` when calling a menu from another function (configMain.ps1) results in the `continue` being applied to the beginning of the function rather than the `elseif` statement its nested under. This was not a fixable issue given my current scripting knowledge so I left it to be a bit wonky.
* email didn't work the first time
  * I must have had a small typo in my email address in my Email.ps1 file because it kept throwing errors, this fix was eventually to retype my email address and it worked??
* always sent the "body text" email alongside the at-risk users
  * fixed by commenting the test command out of my Email.ps1 file
* didn't display "count" in the email
  * getAtRiskUsers only returns Object "Name" by default in Event-Logs.ps1. I updated getAtRiskUsers to include object Count in the [pscustomobject] table.
* ah.... schedule send
  * did not work at first :( fix ending up being:
    * <img width="870" height="47" alt="image" src="https://github.com/user-attachments/assets/d118f153-599c-4708-8d74-651b6af8c842" />