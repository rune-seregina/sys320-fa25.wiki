Objective: <br></br>
Create a menu in a bash script that contains various functions for viewing the Apache Log Menu.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [apacheLogMenu-1.bash](#apacheLogMenu-1.bash)
    - [function displayAllLogs(){](#function-displayalllogs)
    - [function displayOnlyIPs(){](#function-displayonlyips)
    - [function displayOnlyPages(){#function-displayonlypages)
    - [function histogram(){](#function-histogram)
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
  * Output:
    * <img width="1100" height="355" alt="{E6E266EC-6D94-4A1D-9BE0-077BE66BA320}" src="https://github.com/user-attachments/assets/18e04018-15f2-4458-af83-e143b059a079" />
* #### function displayOnlyIPs(){
  * creates function for displaying only IPs to be called in the menu
  * `cat "$logFile" | cut -d ' ' -f 1 | sort -n | uniq -c`
    * displays all contents of the log file like before
    * then pipes this output to cut the output by spaces and select the first field
    * uses sort to sort the output by `-n` (string numerical value)
    * uses uniq to only display unique IPs and groups them by count using `-c`
* #### function displayOnlyPages(){
  * creates function for displaying only pages to be called in the menu
  * `cat "$logFile" | cut -d ' ' -f 7 | sort | uniq -c | sort -nr`
    * displays all contents of the log file like before
    * then pipes this output to cut the output by spaces and select the seventh field
    * uses sort to display lines in alphabetic order for easier grouping
    * groups pages by unique pages and counts them using `-c`
    * now sorts the grouped pages by most times accessed to least times accessed using `sort -nr` (reverse numerical order)
* #### function histogram(){
  * creates function for displaying a histogram of the visits that day to be called in the menu
  * `local visitsPerDay=$(cat "$logFile" | cut -d " " -f 4,1 | tr -d '['  | sort | uniq)`
    * creates local variable `visitsPerDay`
      * displays all contents of the log file like before 
      * cuts the output by spaces and selects the fourth and first fields
      * trims (deletes) any `[` characters
      * sorts output alphabetically and groups by unique logs
  * `:> newtemp.txt`
    * `:` is the null command in bash (do nothing)
    * `>` redirects empty output to the file
    * this creates a file if it doesn't already exist or empties an existing file
  * `echo "$visitsPerDay" | while read -r line;`
    * pipes the output of `visitsPerDay` and uses `while read -r line` for file processing. It holds each line of the file as we iterate through.
  * `do local withoutHours=$(echo "$line" | cut -d " " -f 2 \ | cut -d ":" -f 1)`
    * for each line do the following... set a local variable `$withoutHours` to the second field of the line when cut by spaces and the first field of the line when then cut by `:` character
  * `local IP=$(echo "$line" | cut -d  " " -f 1)`
    * sets local variable `IP` to the first field when cutting the line by spaces
  * `local newLine="$IP $withoutHours"`
    * the lines to be written to the file include each line's `$withoutHours` output and `$IP` output as local variable `$newLine`
  * `echo "$IP $withoutHours" >> newtemp.txt`
    * saves this to newtemp.txt
  * `done`
    * finishes loop
  * `cat "newtemp.txt" | sort -n | uniq -c`
    * cats the newly updated file to display to the user, after sorting alphabetically and by unique logs
    * saves