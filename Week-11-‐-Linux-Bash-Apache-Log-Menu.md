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
    - [function displayOnlyPages(){](#function-displayonlypages)
    - [function histogram(){](#function-histogram)
    - [function frequentVisitors(){](#function-frequentvisitors)
    - [function suspiciousVisitors(){](#function-suspiciousvisitors)
    - [menu](#menu)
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
  * Output:
    * <img width="222" height="179" alt="{567B8ADD-2768-41F2-995C-87183BCA7CBD}" src="https://github.com/user-attachments/assets/d28b5819-a992-47bc-80fd-4f352e8512d5" />
* #### function displayOnlyPages(){
  * creates function for displaying only pages to be called in the menu
  * `cat "$logFile" | cut -d ' ' -f 7 | sort | uniq -c | sort -nr`
    * displays all contents of the log file like before
    * then pipes this output to cut the output by spaces and select the seventh field
    * uses sort to display lines in alphabetic order for easier grouping
    * groups pages by unique pages and counts them using `-c`
    * now sorts the grouped pages by most times accessed to least times accessed using `sort -nr` (reverse numerical order)
  * Output:
    * <img width="198" height="324" alt="{607D2E88-375F-47BA-A264-64B4C23A2542}" src="https://github.com/user-attachments/assets/edad2c8c-028c-46d9-8908-bc74df585af4" />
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
  * Output:
    * <img width="223" height="179" alt="{0B209D88-1B94-496F-A26C-7667707C964C}" src="https://github.com/user-attachments/assets/1ea9feb3-0e73-4dc9-8493-39809f99f37f" />
* #### function frequentVisitors(){
  * creates function for displaying a frequent visitors (daily visitors >=10) to be called in the menu
  * `frequentVisitors=$(cat "newtemp.txt" | sort | uniq -c | awk '$1 >=10')`
    * creates variable `$frequentVisitors` which takes the output of function `histogram` (results saved in newtemp.txt) and uses awk to only save the lines where the first field (count) is greater or equal to 10
  * Output:
    * <img width="207" height="181" alt="{86285A87-957C-453A-9679-ECBF8A85DA09}" src="https://github.com/user-attachments/assets/2f74bb39-c8ad-4bbe-ae50-a032f5f6b2de" />
* #### function suspiciousVisitors() {
  * creates function for displaying a suspicious visitors (visitors who tried to visit pages including IOCs) to be called in the menu
  * `ioctxt="IOC.txt"`
    * defines the file that includes all the IOCs to check for
  * `logs=$(cat "$logFile")`
    * displays all contents of log file to check
  * `echo "$logs" | egrep -i -f "$ioctxt" | cut -d " " -f 1,7 | sort | uniq -c`
    * echoes logs, then uses `egrep` (advanced pattern matching) with `-i` (ignore case) and `-f` (specify file) to extract the logs that include any lines also seen in ioc.txt
    * cut the ouput by spaces and display the first and seventh fields
    * sort alphabetically and display unique content only with counts
  * Output:
    * <img width="226" height="196" alt="{9C08F58E-4F1D-459F-A49C-F304DB7FA0E8}" src="https://github.com/user-attachments/assets/8ea570af-097b-46b3-be0b-8e95c03a64f6" />
* #### Menu
  * <img width="303" height="270" alt="{05176A2B-AD05-49B3-8E67-7B5E28D7B472}" src="https://github.com/user-attachments/assets/1a26e630-2277-432f-b5ea-f6809e9605e1" />

    * gives user options. iterates until user selects 7 using while. gets user input using `read userInput`