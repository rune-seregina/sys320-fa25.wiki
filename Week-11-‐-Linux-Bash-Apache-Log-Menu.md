Objective: <br></br>
TBD - Page in Progress
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [apacheLogMenu-1.bash](#apacheLogMenu-1.bash)
---
#### Access Scripts for this Lab
* [week11](https://github.com/rune-seregina/sys320-fa25/tree/main/week11)
  * [apacheLogMenu-1.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week11/apacheLogMenu-1.bash)
  * [newtemp.txt](https://github.com/rune-seregina/sys320-fa25/blob/main/week11/newtemp.txt)
  * [IOC.txt](https://github.com/rune-seregina/sys320-fa25/blob/main/week11/IOC.txt)
---
#### apacheLogMenu-1.bash
* `logFile="/var/log/apache2/access.log"`
  * defines the log file 
* #### function displayAllLogs(){
  * creates function for displaying all logs to be called in the menu
  * `cat "$logFile"`
    * displays the entire contents of the log file to the user
* #### function displayOnlyIPs(){
  * creates function for displaying only IPs to be called in the menu
  * `cat "$logFile" | cut -d ' ' -f 1 | sort -n | uniq -c`
    * displays all contents of the log file like before
    * then pipes this output to cut the output by spaces and select the first field
    * uses sort to sort the output by `-n` (string numerical value)
    * uses uniq to only display unique IPs and groups them by count using `-c`
