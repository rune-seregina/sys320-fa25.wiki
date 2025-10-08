**Objective:** <br></br>
Create functions for parsing through different types of event logs using arrays, variables, and more.
***
**Table of contents**
* Intro
  * [Access Scripts for this lab](#access-scripts-for-this-week)
* Technical Content
  * [Initial Setup](#initial-setup)
  * [Deliverable-1: Screenshot of access to your web page](#deliverable-1-screenshot-of-access-to-your-web-page)
  * [Deliverables 2-8: Screenshot of each item (with code and part of results my screenshots) with full code showing](#deliverables-2-8-screenshot-of-each-item-with-code-and-part-of-results-my-screenshots-with-full-code-showing)
***
#### Access Scripts for this lab
* https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ApacheLogs/WindowsApacheLogs.ps1
* https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ApacheLogs/Apache-Logs.ps1
***
#### Initial Setup
* 1. Start your Windows VM
* 2. Install XAMPP
  * https://www.apachefriends.org
  * a. UAC warning = OK
  * b. Select components: select Apache + MySQL + PHP + phpMyAdmin only
  * c. Some Next’s to Finish install (also allow access, if asks)
* 3. Start XAMPP Control Panel
* 4. Click on Start buttons for Apache and MySQL
  * When/If asked, allow both services through firewall in Private & Public networks
* 5. Open a browser and type http://localhost
  * You should see XAMPP default page
* 6. Navigate to the folder "c:\xampp\htdocs" (default files of XAMPP are here)
* 7. Delete the files that are there (under "c:\xampp\htdocs")
* 8. Create a file here called "index.html"
  * Note: I suggest checking the option "File name extensions" on file explorer
* 9. Add the following content 
  * <img width="802" height="466" alt="image" src="https://github.com/user-attachments/assets/2c66c14f-ae79-4b66-a411-b19c9c48f270" />
* 10. Add page1, page2, and page3 accordingly. Make sure you have a link back to main page. Here is the example of page1.html
  * <img width="802" height="466" alt="image" src="https://github.com/user-attachments/assets/8c5c76db-8ab8-4543-8abd-65f1aa8c3da8" />
* 11. Get your IP address with "ipconfig" from cmd or PowerShell
* 12. Access to your webpage through web browser. Make sure you visit every link and every page at least once (index.html, page1.html, page2.html. page3.html)
* 13. Create some not found logs by accessing to a page that does not exist (Do that at least 5 times)
* 14. Ask a friend in the lab to access to your IP address (or use your ubuntu VM) to create 5 (minimum) 404s (not founds) from another IP address
#### Deliverable-1: Screenshot of access to your web page.
* <img width="388" height="180" alt="image" src="https://github.com/user-attachments/assets/db4d9aee-4469-4157-8968-ead5d8d2791d" />
#### Deliverables 2-8: Screenshot of each item (with code and part of results my screenshots) with full code showing
* 2: List all Apache logs of xampp
  * <img width="845" height="496" alt="image" src="https://github.com/user-attachments/assets/aec447f1-3654-4604-bfc0-b97f9953face" />
  * Code: `Get-Content C:\xampp\apache\logs\access.log`
    * `Get-Content` gets the file contents of a specified file
  * Output: unorganized access.log contents
* 3: List last 5 Apache logs
  * <img width="831" height="206" alt="image" src="https://github.com/user-attachments/assets/12df0084-ecc5-47e4-ae75-febb910dd289" />
  * Code: `Get-Content C:\xampp\apache\logs\access.log -Tail 5`
    * `-Tail 5` specifies the last 5 lines of the file
  * Output: last 5 lines of unorganized access.log contents
* 4: Display only logs that contain 404 or 400 error
  * <img width="815" height="349" alt="image" src="https://github.com/user-attachments/assets/c87f81b4-69d5-4d43-bc00-ee939ef86c10" />
  * Code: `Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 ' , ' 400 '`
    * get the file contents of access.log and use `Select-String` to only display lines that contain the string "404" or "400"
  * Output: unorganized access.log contents that are either 404 or 400 errors
* 5: Display only logs that do not contain 200 OK status code
  * <img width="836" height="432" alt="image" src="https://github.com/user-attachments/assets/9a996cca-7252-447f-8dfd-e74db7bf06f9" />
  * Code: `Get-Content C:\xampp\apache\logs\access.log | Select-String -NotMatch ' 200 '`
    * uses `Select-String` again like before but this time with the `-NotMatch` flag to instead exclude all lines in access.log that contain the flag "200"
  * Output: unorganized access.log contents that are not 200 OK status codes
* 6: From every .log file in the directory, only get logs with word "error as an array and display last 5 elements of result array
  * <img width="698" height="250" alt="image" src="https://github.com/user-attachments/assets/5c00f9ac-eb94-4846-861d-ae852b83eb6a" />
  * Code: 
    * `$A = Get-ChildItem C:\xampp\apache\logs\*.log | Select-String -AllMatches 'error'`
      * assigns variable `$A` to to all lines of code in files (gotten using `Get-ChildItem) that match the format `*.log` (anything followed by .log) that include the string `error`
    * `$A[-5..-1]`
      * displays 5th to last element of array (`-5`) to last element of array (`-1`)
  * Output: last 5 elements of array `$A` which contains all logs containing the word "error" in the apache directory
* 7: Display IP Addresses for 404 records
  * <img width="686" height="554" alt="image" src="https://github.com/user-attachments/assets/8b0e7263-173e-48b6-9987-fc407689cf30" />
  * Code: 
    * `$notfounds = Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 '`
      * assigns variable `$notfounds` to all lines in access.log that contain the string 404
    * `$regex = [regex] "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"`
      * assigns variable `$regex` that is the regex that will find ip addresses
    * `$ipsUnorganized = $regex.Matches($notfounds)`
      * assigns variable `$ipsUnorganized` to all ips in the lines under `$notfounds` using regex
    * `$ips = @()`
      * creates an empty array for storing organized ips
    * `for($i=0; $i -lt $ipsUnorganized.Count; $i++){`
      * this will number each line so it looks better
    * `$ips += [pscustomobject]@{ "IP" = $ipsUnorganized[$i].Value; }`
      * assigns a pscustomobject to create a column that says IP to the list of organized IPs
  * Output: list of organized IPs under an IP column
* 8: Count IPs from #7
  * <img width="376" height="197" alt="image" src="https://github.com/user-attachments/assets/fb8b927c-d7b7-46ca-81a5-bbf342e13f3d" />
  * Code: 
    * `$ipsoftens = $ips | Where-Object { $_.IP -ilike "10.*" }`
      * assigns variable `$ipsoftens` to ips saved in `$ips` that start with 10.
    * `$counts = $ipsoftens | Group-Object -Property IP`
      * groups similar IPs together and saves to variable `$counts`
    * `$counts | Select-Object Count, Name`
      * displays count and name from `$counts`
  * Output: ips displayed by how often they showed up
* 9: 1. Write a function in a file called Apache-Logs.ps1 that will take 3 inputs:
  * A) The page visited or referred from (index.html, page1.html, ...)
  * B) HTTP code returned
  * C) Name of the web browser
  * Gives 1 output:
    * IP addresses that have visited the given page or referred from, with the given web browser, and got the given HTTP response
  * Use dot notation to call your function from a file called main.ps1
  * (Count the IP addresses as you did in Deliverable 8)
  * <img width="591" height="191" alt="image" src="https://github.com/user-attachments/assets/bcc3caa4-4025-403e-bb1c-df90642d6d9b" />

    * Code:
      * `function Get-ApacheLogIPs ($Page, $HTTPCode, $Browser) {`
        * has user input variables for page, http code, and browser
      * `$regex = [regex] "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"`
        * uses the same IP address regex as before to define IP addresses
      * `$filteredLogs = Get-Content C:\xampp\apache\logs\access.log | Select-String $Page | Select-String $HTTPCode | Select-String $Browser`
        * uses `Select-String` to select strings that match all of the user's criteria
      * the rest of the code is taken from deliverables 7&8 for sorting the logs by IP address & count
    * Output: formatted table of IP addresses sorted by count of the logs that meet the criteria specified by the user