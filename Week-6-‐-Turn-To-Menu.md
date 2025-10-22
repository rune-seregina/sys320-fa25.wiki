Objective: <br></br>
Demonstrate the ability to reuse and integrate previously created PowerShell scripts by using dot-sourcing (dot notation) instead of copying and pasting functions.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Joins](#joins)
  - [Menu Input](#menu-input)
  - [1. Display last 10 apache logs (Utilize function ApacheLogs1 from assignment Parsing Apache Logs)](#1-display-last-10-apache-logs-utilize-function-apachelogs1-from-assignment-parsing-apache-logs)
  - [2. Display last 10 failed logins for all users (Utilize function getFailedLogins from lab Local User Management Menu)](#2-display-last-10-failed-logins-for-all-users-utilize-function-getfailedlogins-from-lab-local-user-management-menu)
  - [3. Display at risk users (Utilize your function from lab Local User Management Menu)](#3-display-at-risk-users-utilize-your-function-from-lab-local-user-management-menu)
  - [4. Start Chrome web browser and navigate it to champlain.edu - if no instances of Chrome is running (from lab Process Management - 1)](#4-start-chrome-web-browser-and-navigate-it-to-champlainedu---if-no-instances-of-chrome-is-running-from-lab-process-management---1)
  - [5. Exit](#5-exit)
  - [Prompt the menu till user enters 5. Verify that user only enters 1-5. Display proper verification messages.](#prompt-the-menu-till-user-enters-5-verify-that-user-only-enters-1-5-display-proper-verification-messages)
---
#### Access Scripts for this Lab
* [TurnToMenu.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/TurnToMenu.ps1)
---
#### Joins
* `﻿. (Join-Path $PSScriptRoot Week4WebScraping\ApacheLogs\LastTenLogs.ps1)`
  * I did not have a specific "last ten logs" function in my WindowsApacheLogs.ps1 or my Parse-Apache-Logs.ps1 so I used snippets from both to create LastTenLogs.ps1. This combines the following code
  * `Get-Content C:\xampp\apache\logs\access.log -Tail 10`
    * taken from WindowsApacheLogs.ps1, this gets the last 10 logs in access.log
  * <img width="436" height="284" alt="image" src="https://github.com/user-attachments/assets/c8c7fe8a-7a18-440b-8cd1-cc39fb5bd480" />
    * taken from Parse-Apache-Logs.ps1, this creates a custom table to organize the Apache logs. [Click for more notes](https://github.com/rune-seregina/sys320-fa25/wiki/Week-4-%E2%80%90-Parsing-Apache-Logs#deliverable-1-call-your-function-from-mainps1-file-you-have-created-earlier-for-the-class-activity-and-submit-your-code-to-github-share-the-link)
* `. (Join-Path $PSScriptRoot Week1PowerShellScripts\ChromeInstance.ps1)`
  * I turned my script in ChromeInstance.ps1 into a function called chromeinstance() without making any additional changes. [More info here](https://github.com/rune-seregina/sys320-fa25/wiki/Week-2-%E2%80%90-Process-Management-1#4-write-a-powershell-script-that-if-an-instance-of-it-is-not-running-already-it-starts-google-chrome-web-browser-and-directs-it-to-champlainedu-if-an-instance-is-already-running-stops-it)
* `. (Join-Path $PSScriptRoot LocalUserManagement\Event-Logs.ps1)`
  * my menu uses the function `getAtRiskUsers`
  * this function first uses a different function in Event-Logs.ps1 (`getFailedLogins`) and groups the logs by the user property to then assign users as "at first users" if they have more than 10 failed login attempts.
#### Menu input
* `$Prompt += "Please choose your operation:n"`
  * the text to be printed to the console as menu options for the user to pick from
* `$operation = $true
  * sets a permanent variable to allow the menu script to run continuously until the user exits
* `while($operation){`
  * see above
* `Write-Host $Prompt | Out-String`
  * writes `$prompt` to console
* $choice = Read-Host 
  * asks for the user input and reads it
#### 1. Display last 10 apache logs (Utilize function ApacheLogs1 from assignment Parsing Apache Logs)
* `if ($choice -eq 1) {`
  * after making sure the input is a valid number 1-5 [(see verification)]((#prompt-the-menu-till-user-enters-5-verify-that-user-only-enters-1-5-display-proper-verification-messages)), cycle through choices 1-5 using if/elseif for the corresponding user choices.
* `$lasttenlogs = lastTenLogs`
  * explanation
* `$lasttenlogs | Format-Table -AutoSize -Wrap`
  * explanation
#### 2. Display last 10 failed logins for all users (Utilize function getFailedLogins from lab Local User Management Menu)
* `elseif ($choice -eq 2) {`
  * explanation
* `$allFailures = getFailedLogins 10000 # very big number`
  * explanation
* `$lasttenfailures = $allfailures | Sort-Object TimeGenerated -Descending | Select-Object -First 10`
  * explanation
*`$lasttenfailures | Format-Table -AutoSize`
  * explanation
#### 3. Display at risk users (Utilize your function from lab Local User Management Menu)
* `$atRiskUsers = getAtRiskUsers 10000`
  * explanation
* `if ($atRiskUsers.Count -eq 0) {`
  * explanation
* `Write-Host "No at risk users found" }`
  * explanation
*  `else {`
  * explanation
*  `Write-Host "At risk users:"`
  * explanation
* `$atRiskUsers | ForEach-Object { Write-Host $_ } }`
  * explanation
#### 4. Start Chrome web browser and navigate it to champlain.edu - if no instances of Chrome is running (from lab Process Management - 1)
* `chromeinstance`
  * explanation
#### 5. Exit
* `else {`
  * explanation
*  `break`
  * explanation
#### Prompt the menu till user enters 5. Verify that user only enters 1-5. Display proper verification messages.
* `if($choice -match '^[1-5]$') {`
  * explanation
* `else { Write-Host "Invalid choice. Please select a number 1-5." }`
  * explanation
* Verification messages:
  * "You chose option 1. Displaying last 10 Apache Logs..."
  * "You chose option 2. Displaying last 10 failed login attempts for all users..."
  * "You chose option 3. Displaying at-risk users (10+ failed login attempts)..."
  * "You chose option 4. Opening Chrome and navigating to champlain.edu..."
  * ""You chose option 5. Quitting...""