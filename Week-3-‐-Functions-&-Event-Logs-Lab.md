**Objective:** <br></br>
Create functions for parsing through different types of event logs using arrays, variables, and more.
***
**Table of contents**
* Intro
  * [Access Scripts for this week](#access-scripts-for-this-week)
  * [Resources & Guides](#resources--guides)
* Technical Content
  * [1. Get login and logoff records from Windows Events](#1-get-login-and-logoff-records-from-windows-events)
  * [2. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.](#2-loop-over-each-log-returned-by-get-eventlog-and-process-the-records-one-by-one-to-form-a-new-custom-return-object)
  * [3) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property.](#3-use-system-security-principle-securityidentifier-to-translate-the-user-id-to-username-do-this-on-the-user-property)
  * [4) Turn your script into a function](#4-turn-your-script-into-a-function)
  * [5) Create another function to obtain computer start and shut-down times](#5-create-another-function-to-obtain-computer-start-and-shutdown-times)
  * [6) Create another script file and use dot notation to call functions from your first script file.](#6-create-another-script-file-and-use-dot-notation-to-call-functions-from-your-first-script-file)
    * [Deliverable 1: Upload a screenshot of your final screen running. Show both code and results.](#deliverable-1-upload-a-screenshot-of-your-final-screen-running-show-both-code-and-results)
* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
#### Access Scripts for this week
* https://github.com/rune-seregina/sys320-fa25/tree/main/Week3EventLogs
***
### Resources & Guides
* x
***
* #### 1. Get login and logoff records from Windows Events
* [Get-EventLog](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1)
* default parameter "LogName" is set to system
* [Microsoft-Windows-Winlogon](https://learn.microsoft.com/en-us/windows/win32/secauthn/winlogon)
* `Get-EventLog System -Source Microsoft=Windowslogon`
  * <img width="913" height="176" alt="image" src="https://github.com/user-attachments/assets/5ed52658-aa39-4154-b62b-c7d133fb568e" />
* #### 2. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.
  * A) New object will have 4 properties for display:
    * 1. Time: TimeGenerated obtained originally from event logs
    * 2. Id: InstanceId obtained originally from event logs
    * 3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
    * 4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.
  * B) Event logs will be obtained for the last 14 days
  * <img width="755" height="440" alt="image" src="https://github.com/user-attachments/assets/bb14e595-2ef9-4596-a5d6-cddf3ae095a3" />

    * assigns the variable `$loginouts` to the system logs from `Microsoft-Windows-Winlogon` from the past 14 days
    * creates empty array `$loginoutsTable`
    * iterates over each log in $loginouts using `-lt` and `.Count` (less than count)
    * create variable `$event` to specifically save relevant logs from `$loginouts` to save to $loginoutsTable
    * relevant logs include those within `.EventID -eq 7001` or `7002` (login vs logoff)
    * create `$user` variable to store user ID
      * `.ReplacementStrings` is a property of event log entry objects, which are arrays of strings containing specific values of an event message. In this case I'm selecting element `[1]`, which is the user ID.
    * put all of it together in `$loginoutsTable` using [pscustomobject](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-pscustomobject?view=powershell-7.5)
* #### 3) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. 
  * <img width="706" height="49" alt="image" src="https://github.com/user-attachments/assets/d3b40b8e-527a-4529-a3dd-f82498e2a5df" />
  * create variable `$sid` to store [SecurityIdentifier](https://learn.microsoft.com/en-us/dotnet/api/system.security.principal.securityidentifier?view=net-9.0) (sid) class of all sids stored in `$loginouts` using the `.ReplacementStrings[1]` method we used before
  * take the `$sid` outputs and `.Translate` to usernames using the [NTAccount](https://learn.microsoft.com/en-us/dotnet/api/system.security.principal.ntaccount?view=net-9.0) class, now saving this to `$user` variable
  * Output after this conversion:
    * <img width="481" height="91" alt="image" src="https://github.com/user-attachments/assets/cae1346c-cadf-4ed6-9ab2-0e12cb31dfe7" />
* #### 4) Turn your script into a function 
  * such that:
    * A) it will take 1 input variable and return the table of results.
    * B) The input is the number of days for which you will obtain the logs.
    * C) Call your function with the parameter and print the results on the screen
  * [F_loginouts.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week3EventLogs/F_loginouts.ps1)
    * <img width="733" height="135" alt="image" src="https://github.com/user-attachments/assets/c26809ac-6a23-4b37-b5da-88581d6faee7" />

      * created a function description
      * adds a user input variable `$Days` to the line of code that gets the logs from a certain amount of days
      * called the function at the bottom of the file with `Get-LoginOutEvents 3` (or replace 3 with any other number of days
* #### 5) Create another function to obtain computer start and shut-down times.
  * The returned object will have the same properties as your first function. Time, Id, Event, User
  * Note: The EventId you can use for shut-downs is 6006. Find the EventId for start yourself. 
    * 1. Time: TimeGenerated obtained originally from event logs
    * 2. Id: EventId (Not InstanceId) obtained originally from event logs
    * 3. Event: Assign a custom string value based on EventId
    * 4. User: You can use the constant value: "System" 
    * <img width="599" height="113" alt="image" src="https://github.com/user-attachments/assets/43ec278d-d858-4cc8-ab8d-8f8086af2ce0" />

      * I used a similar format as my loginouts function, but made some changes:
      * variable `$shutdowns` stores system logs from the source "EventLog" after a user input date
      * table `$shutdownsTable` iterates over eventlog logs and finds events with eventID `6005` or `6006` to save only events that are starts or shutdowns
    * <img width="607" height="104" alt="image" src="https://github.com/user-attachments/assets/444bf340-e15e-4527-947d-d95fa4821315" />

      * I added a new line of code before saving the results to my `$shutdownsTable` array because I was having some issues with non-`6005` or non-`6006` events showing with an empty eventID, so this new line of code only saves the event to my table if the eventID is not empty
      * `pscustomobject` is used with the new constraints
    * Output:
      * <img width="476" height="97" alt="image" src="https://github.com/user-attachments/assets/7096cbbf-1134-46e2-890a-549c16c2748a" />
* #### 6) Create another script file and use dot notation to call functions from your first script file. 
  * [Main.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week3EventLogs/Main.ps1)
  * used `. (Join-Path $PSScriptRoot "filename")` to join the files to my main file
* #### Deliverable 1: Upload a screenshot of your final screen running. Show both code and results.
  * <img width="453" height="462" alt="image" src="https://github.com/user-attachments/assets/9adda219-56ff-4064-b227-4475a0f6eed7" />
***
#### Troubleshooting
* Had some back and forth where sometimes event logs would use eventID 6229 for Event log service startups and eventID 6222 for Event log service shutdowns. Had to tweak my code a little bit to get the logs from the correct source that used 6005 and 6006 as eventIDs.
  * <img width="839" height="39" alt="image" src="https://github.com/user-attachments/assets/93189332-5273-4aa3-93f2-acbaed37dcc9" />
  * <img width="126" height="20" alt="image" src="https://github.com/user-attachments/assets/58889343-653e-4a5b-873f-d931b3987f10" />
***
#### **Reflection** <br></br>
I had a fun time because the scripting in this lab felt like scripting I could use in the real world to obtain logs!