## This page is a WIP and has not been fully updated but includes screenshots :)
Objective: <br></br>
Create a PowerShell scraper that parses a Courses HTML table into a table (custom objects), improve the Days field by translating it into an array of day names, and run queries on the resulting table (filters, sorting, grouping).
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Initial Setup](#initial-setup)
  - [3. Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.](#3-write-a-powershell-function-that-scrapes-the-table-from-the-web-page-and-saves-the-content-to-a-custom-object)
  - [Lets improve on it. Days property does not seem very standard. We can turn it to an array by a translator function. Write a translator function where your first function is.](#lets-improve-on-it-days-property-does-not-seem-very-standard-we-can-turn-it-to-an-array-by-a-translator-function-write-a-translator-function-where-your-first-function-is)
---
#### Access Scripts for this Lab
* [Main.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ScrapeChamplain/Main.ps1)
* [ScrapeChamplain.ps1](https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/ScrapeChamplain/ScrapeChamplain.ps1)
---
#### Initial Setup
1. Put "Courses.html" in your "C:\xampp\htdocs" directory. Make sure your web server is on and you can access to your page from a web browser.

2. Observe the HTML structure of the page (by right click -> inspect) on your web browser. You should see that the data is in table format.
  * `<tr>  -> Table Row`
  * `<td> -> Table Column`

#### 3. Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.
* <img width="656" height="527" alt="image" src="https://github.com/user-attachments/assets/36a9eabf-f2db-41a3-8f5f-008956eb8c1e" />

  * Code: 
    * gatherClasses()
      * `$page = Invoke-WebRequest -TimeoutSec 2 http://10.0.17.21/Courses.html`
        * uses `Invoke-WebRequest` to get the webpage and stores it in `$page`
      * `$trs = $page.ParsedHtml.body.getElementsbyTagName("tr")`
        * parses the HTML of the page to find all elements with the tag name "tr" and saves to variable `$trs`
      * `$FullTable = @()`
        * creates an empty array so I can later make a pscustomobject
      * `for($i=1; $i -lt $trs.Length; $i++){`
        * iterates over each tr element to:
      * `$tds = $trs[$i].getElementsByTagName("td")`
        * find each `$td` element (under tr elements in the HTML code) and save it to variable `$tds`
      * `$FullTable += [pscustomobject]@{`...
        * uses `pscustomobject` to create a table for each class that includes the class code, title, days, time start, time end, instructor, and location using array numbers to map each element of each td to a column of the table
#### Lets improve on it. Days property does not seem very standard. We can turn it to an array by a translator function. Write a translator function where your first function is.
* A. Takes the table returned from the first function
* B. Replaces Days property with an actual array of days
* C. Returns the renewed table
  * <img width="569" height="495" alt="image" src="https://github.com/user-attachments/assets/f8fcd42a-9d66-4606-8279-f6f01de71a91" /> 

  * Code: 
    * daysTranslator($FullTable) > uses $FullTable from gatherClasses
      * `for ($i=0; $i -lt $FullTable.length; $i++){`
        * explanation
      * `$Days = @()`
        * explanation
      * `if($FullTable[$i].Days -ilike "M") { $Days += "Monday" }`
        * explanation
      * `"*T[TWF]*"`
        * explanation
      * `"*W*"`
        * explanation
      * `"*TH*"`
        * explanation
      * `"*F*"`
        * explanation
      * `$FullTable[$i].Days = $Days`
        * explanation
    * Calling from main.ps1:
      * `daysTranslator(gatherClasses)`
        * explanation
      * `$FullTable = gatherClasses`
        * explanation
      * `$FullTable = daysTranslator $FullTable`
        * explanation

#### Lets start the queries:
  * i) List all the classes of the instructor Furkan Paligu
    * <img width="716" height="550" alt="image" src="https://github.com/user-attachments/assets/cb392971-7e98-41d5-9854-59724934d650" />
  * ii) List all the classes of JOYC 310 on Mondays, only display Class Code and Times. Sort by Start Time (I did Thursday instead lol oops!!!)
    * <img width="824" height="219" alt="image" src="https://github.com/user-attachments/assets/1d6fe844-b425-4815-bc13-e21db6c4550d" />
  * iii) Make a list of all the instructors that teach at least 1 course in one of the courses: SYS, NET, SEC, FOR, CSI, DAT. Sort by name and make it unique
    * <img width="729" height="504" alt="image" src="https://github.com/user-attachments/assets/de78c4f9-54b9-4fa0-833d-3e9b9ef078bc" />
  * iv) Group all the instructors by the number of classes they are teaching, sort by the number of classes they are teaching
    * <img width="769" height="430" alt="image" src="https://github.com/user-attachments/assets/55fc12e3-65c5-4a8c-a9ce-3f57316cc0ae" />