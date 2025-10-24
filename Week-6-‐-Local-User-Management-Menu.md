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
      * after prompting the user to enter a number for the choice and storing it in `$choice`, if their number matches a number that was a listed choice it will proceed to the operation of their choosing
    * `$enabledUsers = getEnabledUsers`
      * run the getEnabledUsers script and saves output in variable `$enabledUsers`
    * `Write-Host ($enabledUsers | Format-Table | Out-String) }`
      * write the contentents of `$enabledUsers` to the console after formatting it neatly and [converting it to a string](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/out-string?view=powershell-7.5)
  * Users.ps1 (getEnabledUsers)
    * `$enabledUsers = Get-LocalUser | Where-Object { $_.Enabled -ilike "True" } | Select-Object Name, SID`
      * [Gets local user accounts](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser?view=powershell-5.1) and then only returns where the "enabled" property is true, and only selects the objects "Name" and "SID"
    * `return $enabledUsers`
      * returns list of enabled users to be brought back to userMain.ps1 for formatting and printing to console
#### 2) List disabled users
* <img width="470" height="131" alt="image" src="https://github.com/user-attachments/assets/42224203-9386-429e-95dd-3bed08106c97" />

  * userMain.ps1
    * `elseif($choice -eq 2){`
      * if choice =/= 1, script will continue and catch other selected options using `elseif`
  * Users.ps1 (getNotEnabledUsers)
    * `$notEnabledUsers = Get-LocalUser | Where-Object { $_.Enabled -ilike "False" } | Select-Object Name, SID`
      * same as getEnabledUsers, except where the enabled property is false instead of true
#### 3) Create a User
* <img width="772" height="475" alt="image" src="https://github.com/user-attachments/assets/255c11e0-42f8-477f-a4e6-ee40107012c9" />

  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the new user"`
      * prompts the user to write a username and saves the user input in variable `$name`
    * `$securePassword = Read-Host -AsSecureString -Prompt "Please enter the password for the new user"`
      * [notes on secure password](https://github.com/rune-seregina/sys320-fa25/wiki/Week-6-%E2%80%90-Menu-Notes)
      * prompts the user to enter a password, using `-AsSecureString` to [allow for more security](https://www.pdq.com/blog/secure-password-with-powershell-encrypting-credentials/)
    * `$bstr = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)`
      * explanation
    * `$password = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($bstr)`
      * [converts the password to plaintext](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.marshal.securestringtobstr?view=net-9.0) for verification purposes
    * `if (checkUser $name) { Write-Host "User already exists." continue }`
      * after running the checkUser script to see if the name exists, a returned value of `$true` will reprompt the user to type a name that does not already exist
    * `if (-not (checkPassword $password)) { Write-Host "Password does not meet requirements." continue }`
      * if any of the password verification criteria fail, reprompt the user to enter a valid password.
    * `createAUser $name $password`
      * if both the username and password are valid, this part of the script will be reached and the name and password will be used in the createAUser function to create a user
    * `Write-Host "User: $name is created." | Out-String`
      * verification message !
  * Users.ps1 (checkUser)
    * `$checkusername = Get-LocalUser -Name $name -ErrorAction SilentlyContinue`
      * tests to see if a user with the property "name" that matches the user-given username can be found and stores the username in `$checkusername`, or stores nothing in `$checkusername` if no matches are found
    * `if ($null -ne $checkusername) { return $true }`
      * if a username exists (`-ne $null` means "something" is stored in the variable), return that checkUser DID find a username
    * `else { return $false }`
      * `else` would mean that nothing was stored in `$checkusername` and no matching user was found, so return false in this case
  * Users.ps1 (createAUser)
    * `$params = @{ Name = $name, Password = $securePassword }
      * takes verified `$name` and `$securePassword` variables to be used in user creation
    * `$newUser = New-LocalUser @params`
      * [creates a new local user](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser?view=powershell-5.1) with the specified parameters
    * `Set-LocalUser $newUser -PasswordNeverExpires $false`
      * [modifies the user account](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/set-localuser?view=powershell-5.1) so that the passwordneverexpires parameter is false
    * `Disable-LocalUser $newUser`
      * disables the new local user
  * String-Helper.ps1 (checkPassword)
    * `if ($password.Length -lt 6) { return $false }`
      * checks for the following criteria: password length must be at least 6 characters. return false if password length is shorter than 6 characters.
    * `if ($password -notmatch '[!@#$%^&*()_\-+=\[\]{};:''"",.<>\?\\|]') { return $false }`
      * checks for the following criteria: password must contain a special character. I created a regex of all possible special characters, so if none of these exist in the user password, return false.
    * `if ($password -notmatch '[0-9]') { return $false }`
      * checks for the following criteria: password must contain a number. there is a regex of digits 0-9 and if none exist in the password, return false
    * `if ($password -notmatch '[a-zA-Z]') { return $false }`
      * checks for the following criteria: password must contain a letter a-z. there is a regex of all lowercase and uppercase letters, and if none can be found, return false.
    * `return $true`
      * if the script reaches this point, all criteria have been passed and password is valid.
  * Success:
    * <img width="386" height="227" alt="image" src="https://github.com/user-attachments/assets/85726787-419c-4aa0-9c23-a4ac50629f4b" />
  * Error Catching:
    * <img width="374" height="207" alt="image" src="https://github.com/user-attachments/assets/4df49df2-9d04-415e-850b-5e2c14723999" />
    * <img width="390" height="217" alt="image" src="https://github.com/user-attachments/assets/f5e1a721-0603-4bc0-9b6a-8f08e4c51718" />
#### 4) Remove a user
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user to be removed"`
      * prompt the user for a username to be removed and store it in the variable `$name`
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * in this case, we want to check if the user does exist, so if checkUser returns false, re-prompt the user to enter an existing username to remove
    * `else { removeAUser $name }`
      * if `else`, that means checkUser returned true, and the removeAUser function can be run on the given username
    * `Write-Host "User: $name Removed." | Out-String`
      * verification !
  * Users.ps1 (removeAUser)
    * `$userToBeDeleted = Get-LocalUser | Where-Object { $_.name -ilike $name }`
      * store the user that matches the given username in `$userToBeDeleted`
    * `Remove-LocalUser $userToBeDeleted`
      * remove that user 
  * Success
    * <img width="433" height="28" alt="image" src="https://github.com/user-attachments/assets/acbceea8-9701-44fb-8419-edde7520ff0b" />
  * Error catching
    * <img width="466" height="50" alt="image" src="https://github.com/user-attachments/assets/5c2aa3ca-ad9f-4484-b780-5d632644874e" />
#### 5) Enable a user
  * userMain.ps1
    * if (-not (checkUser $name)) { Write-Host "User does not exist." continue }
      * same as before, user needs to exist for the user to be enabled, so if checkUser returns that the user does not exist, re prompt the user to enter a valid name
    * `enableAUser $name`
      * run the enableAUser function if it passes the checkUser check
    * `Write-Host "User: $name Enabled." | Out-String`
      * verification !
  * Users.ps1
    * `$userToBeEnabled = Get-LocalUser | Where-Object { $_.name -ilike $name }`
      * similar to removing a user, find which user matches the given username using `Get-LocalUser`
    * `Enable-LocalUser $userToBeEnabled`
      * enable that given user
  * Success
    * <img width="493" height="44" alt="image" src="https://github.com/user-attachments/assets/d7d9b6d6-35f3-41ff-96a0-68ed92be0d2b" />
  * Error handling
    * <img width="442" height="49" alt="image" src="https://github.com/user-attachments/assets/6e0992da-af58-41b4-be37-10a552a4ba1d" />
#### 6) Disable a user
  * userMain.ps1
    * `disableAUser $name`
      * after checking that the username exists by running it through checkUser, run the disableAUser function
    * `Write-Host "User: $name Disabled." | Out-String`
      * verification !
  * Users.ps1 (removeAUser
    * `$userToBeDeleted = Get-LocalUser | Where-Object { $_.name -ilike $name }`
      * similar to enableAUser, but this time finding the user that we want to disable
    * `Disable-LocalUser $userToBeDeleted`
      * disables the given user
* Success
  * <img width="478" height="48" alt="image" src="https://github.com/user-attachments/assets/cd0060e4-bce8-4935-986c-189c62061c09" />
* Error Handling
  * <img width="464" height="47" alt="image" src="https://github.com/user-attachments/assets/c5a73317-5e57-4164-bfa4-231caaae1b29" />
#### 7) Get LoginOuts
  * userMain.ps1
    * `$name = Read-Host -Prompt "Please enter the username for the user logs"`
      * I always need to prompt the user for the username of the user they want to perform an action on
    * `if (-not (checkUser $name)) { Write-Host "User does not exist." continue }`
      * and always verify that it either exists or doesn't exist using checkUser
    * `$days = Read-Host -Prompt "Enter number of days to check logins"`
      * in this case, I also need a number of days to check logins as it is a required parameter for my getLogInAndOffs function. the input validation for $days is shown later
    * `$userLogins = getLogInAndOffs $days`
      * after verifying both the username and the number of days as valid inputs, run the getLogInAndOffs function and store the results in variable `$userLogins`
    * `Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name"} | Format-Table | Out-String)`
      * just to verify again, use `Where-Object` to only print the logs that pertain to the user to the console, and format using `Format-Table` and `Out-String`
  * Event-Logs.ps1 (getLogInAndOffs)
    * `$loginouts = Get-EventLog system -source Microsoft-Windows-Winlogon -After (Get-Date).AddDays("-"+"$timeBack")`
      * [See Notes Here](https://github.com/rune-seregina/sys320-fa25/wiki/Week-3-%E2%80%90-Functions-&-Event-Logs-Lab#4-turn-your-script-into-a-function)
* Success
  * <img width="417" height="165" alt="image" src="https://github.com/user-attachments/assets/6168a417-d320-4557-a43c-c12578bb729b" />
* Error handling
  * <img width="390" height="44" alt="image" src="https://github.com/user-attachments/assets/de75f548-39f2-4c38-b688-bb3cc067166a" />
  * <img width="387" height="56" alt="image" src="https://github.com/user-attachments/assets/18bed6aa-e45a-4459-809f-c5c9c00095c1" />
#### 8) Get Failed login attempts
    * `$userLogins = getFailedLogins $days`
      * after verifying the days input, run getFailedLogins with the required parameter `$days`
    * `Write-Host ($userLogins | Where-Object { $_.User -ilike "*$name"} | Format-Table | Out-String)`
      * print the output after formatting it
  * Event-Logs.ps1 (getFailedLogins)
    * `$failedlogins = Get-EventLog security -After (Get-Date).AddDays("-"+"$timeBack") | Where { $_.InstanceID -eq "4625" }`
      * similar to above, getLogInOffs, but failed logins have an instance ID of 4625, so check for logs that match that.
    * `$failedloginsTable = @()`
      * empty array for formatting failed logins
    * `for($i=0; $i -lt $failedlogins.Count; $i++){`
      * iterate over all logs in `$failedlogins`
    * `$account/domain=""`
      * as two seperate lines, set account and domain to equal nothing so I can fill them in with my script
    * `$usrlines = getMatchingLines $failedlogins[$i].Message "*Account Name*"`
      * from the String-Helper file, get matching lines from $failedlogins and save the "Message" property that contains "Account Name"
    * `$usr = $usrlines[1].Split(":")[1].trim()`
      * gets the username from the account name by splitting and trimming it
    * `dmnlines = getMatchingLines $failedlogins[$i].Message "*Account Domain*"`
      * gets the domain from the account name using String0Helper
    * `$dmn = $dmnlines[1].Split(":")[1].trim()`
      * trims the above to extract just the domain name
    * `$user = $dmn+"\"+$usr;`
      * combines the user and domain name
    * `$failedloginsTable += [pscustomobject]@{"Time" = $failedlogins[$i].TimeGenerated;` ...
      * uses [pscustomobject] to format the failedLoginsTable neatly 
    * `return $failedloginsTable`
      * returns the table back to userMain.ps1
  * String-Helper.ps1 (getMatchingLines)
    * `$allines = @()`
      * empty array to contain all lines
    * `$splitted =  $contents.split([Environment]::NewLine)`
      * splits log contents by new line
    * `for($j=0; $j -lt $splitted.Count; $j++){`
      * iterates over all lines in the splitted content
    * `if($splitted[$j].Length -gt 0){ if($splitted[$j] -ilike $lookline){ $allines += $splitted[$j] } }`
      * checks all lines to see if they match the specified pattern ("`$lookline`")
    * `return $allines`
      * return the matching lines
* Success
  * <img width="498" height="318" alt="image" src="https://github.com/user-attachments/assets/a202eccd-2712-4f57-878b-29578877b264" />
* Error Handling
  * <img width="487" height="48" alt="image" src="https://github.com/user-attachments/assets/3d07ac4a-8654-4088-a678-a3b6dd667a18" />
  * <img width="504" height="61" alt="image" src="https://github.com/user-attachments/assets/3054aae9-5e36-408d-ac55-79eb8e9b7b92" />
#### 9) Get at-risk users
  * userMain.ps1
    * `$days = Read-Host -Prompt "Enter number of days to check failed logins"`
      * days is still a required parameter for getFailedLogins and therefore getAtRiskUsers, get this from the user
    *  `$atRiskUsers = getAtRiskUsers $days`
      * run the function after verifying days input
    * `if ($atRiskUsers.Count -eq 0) { Write-Host "No at risk users found" }`
      * if there were no at risk users found, tell the user
    * `else { Write-Host "At risk users:" $atRiskUsers | ForEach-Object { Write-Host $_ } }`
      * if there are at risk users, list them neatly
  * Event-Logs.ps1 (getAtRiskUsers)
    * `$failed = getFailedLogins $days`
      * run get failed logins for the user given number of days and store results in variable `$failed`
    * `$grouped = $failed | Group-Object -Property User`
      * group the failed logins by the User property and save to variable `$grouped`
    * `$atRiskUsers = $grouped | Where-Object { $_.Count -ge 10 } | Select-Object Name`
      * defines at risk users as grouped users where the count of failed logins is greater than or equal 10. saves the names of these users to `$atRiskUsers`
    * `return $atRiskUsers`
      * returns the at risk users to userMain.ps1
* Success
  * <img width="330" height="57" alt="image" src="https://github.com/user-attachments/assets/88d9d7fd-c93f-47e4-b67f-ec296d3e0baf" />
* Error Handling
  * <img width="343" height="42" alt="image" src="https://github.com/user-attachments/assets/feb28cf2-edf5-4771-8b91-e0e212e2622c" />

#### Test the flow, inputs validation, return of results
* `else { Write-Host "Invalid choice. Please enter a valid number." }` 
  * if the script passes over 1-10 and does not equal any of those numbers, prompt the user to re enter a valid number
* `if ($days -match '[0-9]') { $days = [int]$days }`
  * checks that user input `$days` is a valid integer 0-9. then, converts days into an integer if return true.
* `else { Write-Host "Invalid input, enter a number" continue }`
  * if days did not match 0-9 and is unable to be converted to an integer, re prompt the user to enter a valid number