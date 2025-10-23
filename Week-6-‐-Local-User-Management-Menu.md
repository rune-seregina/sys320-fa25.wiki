Objective: <br></br>
The goal of this lab is to create a modular, menu-driven PowerShell system for managing and analyzing local user information and event logs.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [1) List enabled users](#1-list-enabled-users)
  - [2) List disabled users](#1-list-enabled-users)
  - [3) Create a User](#3-create-a-user)
  - [4) Remove a User](#4-remove-a-user)
  - [5) Enable a User](#5-enable-a-user)
  - [6) Disable a user](#6-disable-a-user)
  - [7) Get LoginOuts](#7-get-loginouts)
  - [8) Get Failed login attempts](#8-get-failed-login-attempts)
  - [9) Get at-risk users](#9-get-at-risk-users)
  - [Test the flow, inputs validation, return of results](#test-the-flow-inputs-validation-return-of-results)
---
#### Access Scripts for this Lab
* [Week6LocalUserManagement](https://github.com/rune-seregina/sys320-fa25/tree/main/Week6LocalUserManagement)
  * [Event-Logs.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week6LocalUserManagement/Event-Logs.ps1)
    * Has function getLogInAndOffs. It also has an additional function called getFailedLogins which displays the failed logins. getFailedLogins also uses a function called getMatchingLines from String-Helper.ps1 in order to parse the account name and account domain from the Message property of the failed login logs. 
  * [String-Helper.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week6LocalUserManagement/String-Helper.ps1)
  * [Users.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week6LocalUserManagement/Users.ps1)
    * Has functions that are related to users of the local system. 
  * [userMain.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week6LocalUserManagement/userMain.ps1)
    * Has a command line menu that loops till the user chooses the option "Exit". It uses functions from other script files.
---
#### 1) List enabled users
* <img width="393" height="76" alt="image" src="https://github.com/user-attachments/assets/c73fb8d4-ff60-4f8d-a222-0efc7c8c3ba3" />

  * userMain.ps1
    *  `if($choice -eq 1){`
      * explanation
    * `$enabledUsers = getEnabledUsers`
      * explanation
    * `Write-Host ($enabledUsers | Format-Table | Out-String) }`
      * explanation
  * Users.ps1 (getEnabledUsers)
    * `$enabledUsers = Get-LocalUser | Where-Object { $_.Enabled -ilike "True" } | Select-Object Name, SID`
      * explanation
    * `return $enabledUsers`
      * explanation
#### 2) List disabled users
* <img width="470" height="131" alt="image" src="https://github.com/user-attachments/assets/42224203-9386-429e-95dd-3bed08106c97" />

  * userMain.ps1
    * `elseif($choice -eq 2){`
      * explanation
    * `$notEnabledUsers = getNotEnabledUsers`
      * explanation
    * `Write-Host ($notEnabledUsers | Format-Table | Out-String)`
      * explanation
  * Users.ps1 (getNotEnabledUsers)
    * `$notEnabledUsers = Get-LocalUser | Where-Object { $_.Enabled -ilike "False" } | Select-Object Name, SID`
      * explanation
    * `return $notEnabledUsers`
      * explanation
#### 3) Create a User
* <img width="772" height="475" alt="image" src="https://github.com/user-attachments/assets/255c11e0-42f8-477f-a4e6-ee40107012c9" />

  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the new user"`
      * explanation
    * `$securePassword = Read-Host -AsSecureString -Prompt "Please enter the password for the new user"`
      * explanation
    * `$bstr = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)`
      * explanation
    * `$password = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($bstr)`
      * explanation
    * `if (checkUser $name) { Write-Host "User already exists." continue }`
      * explanation
    * `if (-not (checkPassword $password)) { Write-Host "Password does not meet requirements." continue }`
      * explanation
    * `createAUser $name $password`
    * `Write-Host "User: $name is created." | Out-String`
  * Users.ps1 (checkUser)
    * `$checkusername = Get-LocalUser -Name $name -ErrorAction SilentlyContinue`
      * explanation
    * `if ($null -ne $checkusername) { return $true }`
      * explanation
    * `else { return $false }`
      * explanation
  * Users.ps1 (createAUser)
    * `function createAUser($name, $password){`
      * explanation
    * `$params = @{ Name = $name, Password = $securePassword }
      * explanation
    * `$newUser = New-LocalUser @params`
      * explanation
    * `Set-LocalUser $newUser -PasswordNeverExpires $false`
      * explanation
    * `Disable-LocalUser $newUser`
      * explanation
  * String-Helper.ps1 (checkPassword
    * `if ($password.Length -lt 6) { return $false }`
      * explanation
    * `if ($password -notmatch '[!@#$%^&*()_\-+=\[\]{};:''"",.<>\?\\|]') { return $false }`
      * explanation
    * `if ($password -notmatch '[0-9]') { return $false }`
      * explanation
    * `if ($password -notmatch '[a-zA-Z]') { return $false }`
      * explanation
    * `return $true`
      * explanation
  * Success:
    * <img width="386" height="227" alt="image" src="https://github.com/user-attachments/assets/85726787-419c-4aa0-9c23-a4ac50629f4b" />
  * Error Catching:
    * <img width="374" height="207" alt="image" src="https://github.com/user-attachments/assets/4df49df2-9d04-415e-850b-5e2c14723999" />
    * <img width="390" height="217" alt="image" src="https://github.com/user-attachments/assets/f5e1a721-0603-4bc0-9b6a-8f08e4c51718" />
#### 4) Remove a user
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user to be removed"`
      * explanation
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * explanation
    * `else { removeAUser $name }`
      * explanation
    * `Write-Host "User: $name Removed." | Out-String`
      * explanation
  * Users.ps1 (removeAUser)
    * `$userToBeDeleted = Get-LocalUser | Where-Object { $_.name -ilike $name }`
      * explanation
    * `Remove-LocalUser $userToBeDeleted`
      * explanation
  * Success
    * <img width="433" height="28" alt="image" src="https://github.com/user-attachments/assets/acbceea8-9701-44fb-8419-edde7520ff0b" />
  * Error catching
    * <img width="466" height="50" alt="image" src="https://github.com/user-attachments/assets/5c2aa3ca-ad9f-4484-b780-5d632644874e" />
#### 5) Enable a user
  * userMain.ps1
    * $name = Read-Host -Prompt "Please enter the username for the user to be enabled"
      * explanation
    * if (-not (checkUser $name)) { Write-Host "User does not exist." continue }
      * explanation
    * `enableAUser $name`
      * explanation
    * `Write-Host "User: $name Enabled." | Out-String`
      * explanation
  * Success
    * <img width="493" height="44" alt="image" src="https://github.com/user-attachments/assets/d7d9b6d6-35f3-41ff-96a0-68ed92be0d2b" />
  * Error handling
    * <img width="442" height="49" alt="image" src="https://github.com/user-attachments/assets/6e0992da-af58-41b4-be37-10a552a4ba1d" />
#### 6) Disable a user
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user to be disabled"`
      * explanation
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * explanation
    * `disableAUser $name`
      * explanation
    * `Write-Host "User: $name Disabled." | Out-String`
      * explanation
  * Users.ps1 (removeAUser
    * `$userToBeDeleted = Get-LocalUser | Where-Object { $_.name -ilike $name }`
      * explanation
    * `Disable-LocalUser $userToBeDeleted`
      * explanation
* Success
  * <img width="478" height="48" alt="image" src="https://github.com/user-attachments/assets/cd0060e4-bce8-4935-986c-189c62061c09" />
* Error Handling
  * <img width="464" height="47" alt="image" src="https://github.com/user-attachments/assets/c5a73317-5e57-4164-bfa4-231caaae1b29" />
#### 7) Get LoginOuts
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user logs"`
      * explanation
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * explanation
    * `$days = Read-Host -Prompt "Enter number of days to check logins"`
      * explanation
    * `$userLogins = getLogInAndOffs $days`
      * explanation
    * `Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name"} | Format-Table | Out-String)`
      * explanation
  * Event-Logs.ps1 (getLogInAndOffs)
    * `$loginouts = Get-EventLog system -source Microsoft-Windows-Winlogon -After (Get-Date).AddDays("-"+"$timeBack")`
      * explanation
    * `$loginoutsTable = @()`
      * explanation
    * `for($i=0; $i -lt $loginouts.Count; $i++){`
      * explanation
    * `$type = ""`
      * explanation
    * `if($loginouts[$i].InstanceID -eq 7001) {$type="Logon"}`
      * explanation
    * `if($loginouts[$i].InstanceID -eq 7002) {$type="Logoff"}`
      * explanation
    * `$user = (New-Object System.Security.Principal.SecurityIdentifier 
$loginouts[$i].ReplacementStrings[1]).Translate([System.Security.Principal.NTAccount])`
      * explanation
    * `$loginoutsTable += [pscustomobject]@{"Time" = $loginouts[$i].TimeGenerated; ` ...
      * explanation
    * `return $loginoutsTable`
      * explanation
* Success
  * <img width="417" height="165" alt="image" src="https://github.com/user-attachments/assets/6168a417-d320-4557-a43c-c12578bb729b" />
* Error handling
  * <img width="390" height="44" alt="image" src="https://github.com/user-attachments/assets/de75f548-39f2-4c38-b688-bb3cc067166a" />
  * <img width="387" height="56" alt="image" src="https://github.com/user-attachments/assets/18bed6aa-e45a-4459-809f-c5c9c00095c1" />
#### 8) Get Failed login attempts
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user's failed login logs"`
      * explanation
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * explanation
    * `$days = Read-Host -Prompt "Enter number of days to check failed login attempts"`
      * explanation
    * `$userLogins = getFailedLogins $days`
      * explanation
    * `Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name"} | Format-Table | Out-String)`
      * explanation
  * Event-Logs.ps1 (getFailedLogins)
    * `$failedlogins = Get-EventLog security -After (Get-Date).AddDays("-"+"$timeBack") | Where { $_.InstanceID -eq "4625" }`
      * explanation
    * `$failedloginsTable = @()`
      * explanation
    * `for($i=0; $i -lt $failedlogins.Count; $i++){`
      * explanation
    * `$account/domain=""`
      * explanation
    * `$usrlines = getMatchingLines $failedlogins[$i].Message "*Account Name*"`
      * explanation
    * `$usr = $usrlines[1].Split(":")[1].trim()`
      * explanation
    * `dmnlines = getMatchingLines $failedlogins[$i].Message "*Account Domain*"`
      * explanation
    * `$dmn = $dmnlines[1].Split(":")[1].trim()`
      * explanation
    * `$user = $dmn+"\"+$usr;`
      * explanation
    * `$failedloginsTable += [pscustomobject]@{"Time" = $failedlogins[$i].TimeGenerated;` ...
      * explanation
    * `return $failedloginsTable`
      * explanation
  * String-Helper.ps1 (getMatchingLines)
    * `$allines = @()`
      * explanation
    * `$splitted =  $contents.split([Environment]::NewLine)`
      * explanation
    * `for($j=0; $j -lt $splitted.Count; $j++){`
      * explanation
    * `if($splitted[$j].Length -gt 0){ if($splitted[$j] -ilike $lookline){ $allines += $splitted[$j] } }`
      * explanation
    * `return $allines`
      * explanation
* Success
  * <img width="498" height="318" alt="image" src="https://github.com/user-attachments/assets/a202eccd-2712-4f57-878b-29578877b264" />
* Error Handling
  * <img width="487" height="48" alt="image" src="https://github.com/user-attachments/assets/3d07ac4a-8654-4088-a678-a3b6dd667a18" />
  * <img width="504" height="61" alt="image" src="https://github.com/user-attachments/assets/3054aae9-5e36-408d-ac55-79eb8e9b7b92" />
#### 9) Get at-risk users
  * userMain.ps1
    * `$days = Read-Host -Prompt "Enter number of days to check failed logins"`
      * explanation
    *  `$atRiskUsers = getAtRiskUsers $days`
      * explanation
    * `if ($atRiskUsers.Count -eq 0) { Write-Host "No at risk users found" }`
      * explanation
    * `else { Write-Host "At risk users:" $atRiskUsers | ForEach-Object { Write-Host $_ } }`
      * explanation
  * Event-Logs.ps1 (getAtRiskUsers)
    * `$failed = getFailedLogins $days`
      * explanation
    * `$grouped = $failed | Group-Object -Property User`
      * explanation
    * `$atRiskUsers = $grouped | Where-Object { $_.Count -ge 10 } | Select-Object Name`
      * explanation
    * `return $atRiskUsers`
      * explanation
* Success
  * <img width="330" height="57" alt="image" src="https://github.com/user-attachments/assets/88d9d7fd-c93f-47e4-b67f-ec296d3e0baf" />
* Error Handling
  * <img width="343" height="42" alt="image" src="https://github.com/user-attachments/assets/feb28cf2-edf5-4771-8b91-e0e212e2622c" />

#### Test the flow, inputs validation, return of results
* `else { Write-Host "Invalid choice. Please enter a valid number." }` 
  * explanation
* `if ($days -match '[0-9]') { $days = [int]$days }`
  * explanation
* `else { Write-Host "Invalid input, enter a number" continue }`
  * explanation