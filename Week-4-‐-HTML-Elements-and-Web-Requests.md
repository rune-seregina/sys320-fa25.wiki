**Objective:** <br></br>
Understand how HTML structure and PowerShell web requests interact, how to access and extract data from a web page programmatically. To create a simple HTML page, host it locally using XAMPP, and use PowerShell web request commands (like Invoke-WebRequest) to analyze and extract information from that page.
***
**Table of contents**
* Intro
  * [Access Scripts for this lab](#access-scripts-for-this-week)
* Technical Content
  * [Initial Setup](#initial-setup)
  * [Deliverables: Run and obtain the results from 9 - 13. Share screenshots that include both the code and the result. (Access to your web page as WEB PAGE, and not as the file. Using Invoke-WebRequest is a must.)](#deliverables-run-and-obtain-the-results-from-9---13-share-screenshots-that-include-both-the-code-and-the-result-access-to-your-web-page-as-web-page-and-not-as-the-file-using-invoke-webrequest-is-a-must)
***
#### Access Scripts for this lab
* https://github.com/rune-seregina/sys320-fa25/blob/main/Week4WebScraping/HTML_Elements.ps1
***
#### Initial Setup
* 1 - Navigate to the folder “C:\xampp\htdocs”:
* 2 - Create a new file here called ToBeScraped.html
* 3 - Add the following content:
  * <img width="975" height="921" alt="image" src="https://github.com/user-attachments/assets/8c8a178b-e811-4649-a696-c90aa9ac0b73" />
#### Deliverables: Run and obtain the results from 9 - 13. Share screenshots that include both the code and the result. (Access to your web page as WEB PAGE, and not as the file. Using Invoke-WebRequest is a must.)
  * 9. Get the link count from your web page.
    * <img width="701" height="171" alt="image" src="https://github.com/user-attachments/assets/330ea756-c324-4803-9bf6-b5f6926bc114" />

      * Code:
        * `﻿$scraped_page = Invoke-WebRequest -TimeoutSec 10 http://10.0.17.21/ToBeScraped.html`
          * [Invoke-WebRequest](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-7.5) gets content from a web page on the internet, which I'm using to access my own webpage, ToBeScraped.html. `TimeoutSec` specifies how long the request can be pending before it times out, 10 seconds in my case.
        * `$scraped_page.Links.Count`
          * as it says... this counts the links on the given web page from `Invoke-WebRequest`
      * Output: the number of links on the given webpage
  * 10 - Get the links as HTML elements.
    * <img width="597" height="250" alt="image" src="https://github.com/user-attachments/assets/ad35b5eb-3665-4638-ab67-ea47d4b72e56" />

      * Code:
      * Output:
  * 11 - Get the links and display only the URL and its text.
    * <img width="425" height="160" alt="image" src="https://github.com/user-attachments/assets/af87fada-36a9-47ad-acaf-2f97bb0b54ab" />

      * Code:
      * Output:
  * 12 - Get outer text of every element with the tag h2
    * <img width="738" height="156" alt="image" src="https://github.com/user-attachments/assets/40f094a2-354a-40ce-8d57-d5326c2101aa" />

      * Code: `$h2s = $scraped_page.ParsedHtml.body.getElementsByTagName("h2") | select outerText`
        * `ParsedHtml` with the further specifications help to parse the body of the HTML and get the elements with the tag name "h2". Then, I usr select to get the outertext of the elements
      * Output: the outertext of elements with the h2 tag name
  * 13 - Print innerText of every div element that has the class as “div-1”
    * <img width="667" height="193" alt="image" src="https://github.com/user-attachments/assets/dbd32d44-ab3e-4255-b5e0-8a2c273e66d7" />

      * Code:
        * `$divs1 = $scraped_page.ParsedHtml.body.getElementsByTagName("div") | where { `
          * uses similar code above to instead save all elements with the tag name "div" to variable `$divs` (with the further specifications using `where`
        * `$_.getAttributeNode("class").Value -ilike "div-1" } | select innerText`
          * specifies to only select elements with tag name  "div" that have a class value of "div-1" and then gets their innertext
      * Output: innertext of elements with the tag name "div" and the class value "div-1"