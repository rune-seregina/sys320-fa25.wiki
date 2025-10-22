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
  * saves the output of the lasTenLogs function from LastTenLogs.ps1 to varaible $lasttenlogs for further formatting
* `$lasttenlogs | Format-Table -AutoSize -Wrap`
  * formats the logs into a table format for easier readability
#### 2. Display last 10 failed logins for all users (Utilize function getFailedLogins from lab Local User Management Menu)
* `elseif ($choice -eq 2) {`
  * if the choice does not equal 1, the script will continue until a match is found in an elseif block. so if choice does not equal 1 but equals 2, the following will happen.
* `$allFailures = getFailedLogins 10000 # very big number`
  * getFailedLogins from Event-Logs requires the user input "days". Since I want all the logs, I set the days variable to a very big number, and store these logs in $allFailures.
* `$lasttenfailures = $allfailures | Sort-Object TimeGenerated -Descending | Select-Object -First 10`
  * in order to get the 10 most recent logins, I first sort $allFailures by the time generated from most recent to oldest. Then, I select the first 10 objects and save them in a new variable called $lasttenfailures
*`$lasttenfailures | Format-Table -AutoSize`
  * similar to the previous choice, I format the table of failures neatly for readability
#### 3. Display at risk users (Utilize your function from lab Local User Management Menu)
* `$atRiskUsers = getAtRiskUsers 10000`
  * getAskRiskUsers uses failed logins which needs the $days variable to run, which I set to a high number again to get all of the failed logins.
* `if ($atRiskUsers.Count -eq 0) {`
  * if atRiskUsers doesn't have any users,
* `Write-Host "No at risk users found" }`
  * tell the user that there are no at risk users found.
*  `else {`
  * if the at risk user count is NOT 0 and there are users,
*  `Write-Host "At risk users:"`
  * confirm that there are at risk users and
* `$atRiskUsers | ForEach-Object { Write-Host $_ } }`
  * write them all out for the user to see.
#### 4. Start Chrome web browser and navigate it to champlain.edu - if no instances of Chrome is running (from lab Process Management - 1)
* `chromeinstance`
  * runs chromeinstance, which does what the title says and is from Week 1.
#### 5. Exit
* `else {`
  * no more elseifs since the only acceptable user input at this point is 5.
*  `break`
  * "break" means stop running the loop
#### Prompt the menu till user enters 5. Verify that user only enters 1-5. Display proper verification messages.
* `if($choice -match '^[1-5]$') {`
  * this verifies that the user chooses a number 1-5 before continuing the script to see which specific option they chose
* `else { Write-Host "Invalid choice. Please select a number 1-5." }`
  * if the user does not enter a number 1-5, ask them to re-enter a valid number.
* Verification messages:
  * "You chose option 1. Displaying last 10 Apache Logs..."
  * "You chose option 2. Displaying last 10 failed login attempts for all users..."
  * "You chose option 3. Displaying at-risk users (10+ failed login attempts)..."
  * "You chose option 4. Opening Chrome and navigating to champlain.edu..."
  * ""You chose option 5. Quitting...""