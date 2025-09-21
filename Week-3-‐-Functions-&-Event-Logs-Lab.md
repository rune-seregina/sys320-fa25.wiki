**Objective:** <br></br>
x
***
**Table of contents**
* Intro
  * [Resources & Guides](#resources--guides)
* Technical Content
  * x

* Conclusion
  * [Troubleshooting](#troubleshooting)
  * [Reflection](#reflection)
***
### Resources & Guides
* x
***
* 1. Get login and logoff records from Windows Events
* [Get-EventLog](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1)
* default parameter "LogName" is set to system
* [Microsoft-Windows-Winlogon](https://learn.microsoft.com/en-us/windows/win32/secauthn/winlogon)
* `Get-EventLog System -Source Microsoft=Windowslogon`
  * <img width="918" height="260" alt="image" src="https://github.com/user-attachments/assets/a0fcc58b-8d96-408e-8a14-fbd643f617b6" />
* 2. We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.
  * A) New object will have 4 properties for display:
    * 1. Time: TimeGenerated obtained originally from event logs
    * 2. Id: InstanceId obtained originally from event logs
    * 3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
    * 4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.
  * B) Event logs will be obtained for the last 14 days
  * <img width="755" height="440" alt="image" src="https://github.com/user-attachments/assets/bb14e595-2ef9-4596-a5d6-cddf3ae095a3" />
  * 3) (Research how to do this) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. 
  * <img width="706" height="49" alt="image" src="https://github.com/user-attachments/assets/d3b40b8e-527a-4529-a3dd-f82498e2a5df" />
  * <img width="481" height="91" alt="image" src="https://github.com/user-attachments/assets/cae1346c-cadf-4ed6-9ab2-0e12cb31dfe7" />

***
#### Troubleshooting
* x
***
#### **Reflection** <br></br>
x