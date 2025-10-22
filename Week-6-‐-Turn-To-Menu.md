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
  * explanation
* `$lasttenlogs = lastTenLogs`
  * 
#### 2. Display last 10 failed logins for all users (Utilize function getFailedLogins from lab Local User Management Menu) 
#### 3. Display at risk users (Utilize your function from lab Local User Management Menu)
#### 4. Start Chrome web browser and navigate it to champlain.edu - if no instances of Chrome is running (from lab Process Management - 1)
#### 5. Exit
#### Prompt the menu till user enters 5. Verify that user only enters 1-5. Display proper verification messages.