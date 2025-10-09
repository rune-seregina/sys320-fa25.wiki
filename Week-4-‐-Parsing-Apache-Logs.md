**Objective:** <br></br>
Write a PowerShell function that parses Apache Logs word by word into a pscustomobject. Filter the IP property of the return object for 10.* network.
***
**Table of contents**
* Intro
  * [Access Scripts for this lab](#access-scripts-for-this-lab)
* Technical Content
  * [Deliverable-1: Call your function from main.ps1 file you have created earlier for the class activity and submit your code to GitHub. Share the link](#deliverable-1-call-your-function-from-mainps1-file-you-have-created-earlier-for-the-class-activity-and-submit-your-code-to-github-share-the-link)
***
#### Access Scripts for this lab
* [Main.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ApacheLogs/Main.ps1)
* [Parse-Apache-Logs.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ApacheLogs/Parse-Apache-Logs.ps1)
* [Apache-Logs.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ApacheLogs/Apache-Logs.ps1)
***
#### Deliverable-1: Call your function from main.ps1 file you have created earlier for the class activity and submit your code to GitHub. Share the link
* Parse-Apache-Logs.ps1:
  * <img width="875" height="554" alt="image" src="https://github.com/user-attachments/assets/a8e1d3c8-2fd7-47f3-b351-20ee0e2861a2" />
  * 1) gets contents of Apache access logs and stores it to `$logsNotformatted`
  * 2) creates empty array `$tableRecords`
  * 3) numbers each log in `$logsNotformatted`
  * 4) splits apart words in `$logsNotformatted` by using `.Split(" ")` (split at every space) and storing it to `$words`
  * 5) uses `[pscustomobject]` + locating the locations of different properties in the `$words` array to create a formatted log where each property (IP, Time, Method, Page, Protocol, Response, Referrer, and Client) all have their own column in the array and point to the correct "word" of each log 
  * 6) only returns the `$tableRecords` record of logs where the IP starts with 10.
* <img width="945" height="550" alt="image" src="https://github.com/user-attachments/assets/88dcc4e9-4425-4189-995a-64ead636fd72" />

  * Joins Apache-Logs.ps1 which holds the "Get-ApacheLogIPs" function for getting the IPs associated with each Apache log
  * Joins Parse-Apache-Logs.ps1 which holds the "ApacheLogs1" function for parsing Apache logs and sorting them into an organized table
  * Uses Get-ApacheLogIPs to get fetch some logs & IPs
  * uses $tableRecords and ApacheLogs1 to get a table
  * returns the formatted table