Objective: <br></br>
The goal of this lab is to develop Bash scripts to interact with Linux system utilities and Apache web logs.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
  - [Creating Ubuntu Apache Logs](#creating-ubuntu-apache-logs)
  - [Accessing Ubuntu Apache Logs](#accessing-ubuntu-apache-logs)
- Technical Content
  - [Deliverable-1: Screenshot similar to the one above, showing access to the default apache2 page (with IP address showing at URL).](#deliverable-1-screenshot-similar-to-the-one-above-showing-access-to-the-default-apache2-page-with-ip-address-showing-at-url)
  - [Deliverable-2: Share screenshot of the contents of your basic_access_intruder.bash and screenshot of it running like one below](#deliverable-2-share-screenshot-of-the-contents-of-your-basic_access_intruderbash-and-screenshot-of-it-running-like-one-below)
  - [Deliverable-3: Utilizing a series of pipes (using "|") with cut, grep, and trim to display only IP address and page name, for records that indicate access to page2.html. Share a screenshot of the contents of your bash file and a screenshot of your script running the one below (but for page2.html)](#deliverable-3-utilizing-a-series-of-pipes-using--with-cut-grep-and-trim-to-display-only-ip-address-and-page-name-for-records-that-indicate-access-to-page2html-share-a-screenshot-of-the-contents-of-your-bash-file-and-a-screenshot-of-your-script-running-the-one-below-but-for-page2html)
  - [Deliverable-4: Create a function that is called pageCount. This function will return how many times each page was accessed. Share a screenshot of your script. Share a screenshot of your script running like the one below](#deliverable-4-create-a-function-that-is-called-pagecount-this-function-will-return-how-many-times-each-page-was-accessed-share-a-screenshot-of-your-script-share-a-screenshot-of-your-script-running-like-the-one-below)
---
#### Access Scripts for this Lab
* [week10](https://github.com/rune-seregina/sys320-fa25/tree/main/week10)
  * [basic_intruder.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week10/basic_intruder.bash)
  * [lecture.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week10/lecture.bash)
---
#### Creating Ubuntu Apache Logs
* 1. Start your Ubuntu VM
* 2. Start your terminal 
* 3. Update your Ubuntu install utility, type and enter:
  * sudo apt-get update
* 4. Install apache2, type and enter:
  * sudo apt-get install apache2
* 5. Start apache2 as a service, type and enter:
  * service apache2 start
  * service apache2 status
* 6. Get your IP address and take a note of it. Type and enter:
  * ip addr
* 7. Open a web browser and access your IP address to verify your connection. You should see Default Apache2 Page.
#### Deliverable-1: Screenshot similar to the one above, showing access to the default apache2 page (with IP address showing at URL).
* <img width="919" height="558" alt="image" src="https://github.com/user-attachments/assets/de899b17-9355-4eb6-8a2d-2800163121f9" />
* 8. Let's create a few pages. Remove the default index.html in /var/www/html and create your own index.html with the following content:
  * <img width="556" height="360" alt="image" src="https://github.com/user-attachments/assets/31142e79-f206-410d-8554-f6b81a120383" />
* Create page1.html with the following content:
  * <img width="510" height="354" alt="image" src="https://github.com/user-attachments/assets/4472b6d2-3109-43f9-932a-7e35c80d16fb" />
* Create page2.html similarly to page1.html
* 9. Browse through your pages from your web browser by clicking on the links a few times (this will create logs)
* 10. Lets install curl
  * sudo apt-get install curl
* 11. Access to your web page using curl:
* 12. Lets create a script called basic_access_intruder.bash that will access to the web page 20 times in a row:
  * Create the basic_access_intruder.bash file in week11 directory of your working directory
    * a. It will have a for loop that will execute 20 times.
    * b. In your for loop, call curl (from the screenshot above but with your ip address)
#### Deliverable-2: Share screenshot of the contents of your basic_access_intruder.bash and screenshot of it running like one below
* <img width="265" height="115" alt="image" src="https://github.com/user-attachments/assets/7aa7735e-dd14-4ed9-8580-07fb7cdce8a9" />

  * iterates 20 times using `for i in {1..20}
  * uses `do` and `done` to define the loop to be run 20 times
  * for each loop, curl to my IP address
* <img width="422" height="423" alt="image" src="https://github.com/user-attachments/assets/224c5adc-e971-494f-920c-93a30e6d4e20" />
#### Accessing Ubuntu Apache Logs:
* 1. Your Apache logs will be under /var/log/apache2/
* 2. You can use cat, tail, head and similar terminal commands to obtain the contents of a file
* 3. You can use grep, awk and similar commands to filter the contents of a file
* 4. The following script separates the lines (cuts) by space (' ') and only displays 1st and 4th. trim (tr) by delimeter "[" gets rid of the character "["
#### Deliverable-3: Utilizing a series of pipes (using "|") with cut, grep, and trim to display only IP address and page name, for records that indicate access to page2.html. Share a screenshot of the contents of your bash file and a screenshot of your script running the one below (but for page2.html)
* <img width="369" height="88" alt="image" src="https://github.com/user-attachments/assets/0d8b40b7-6a80-4b8c-95ed-77202ed19cc5" />

  * define variable file as the path to access log (/var/log/apache2/access.log)
  * define variable results as the contents of $file (expanded using quotation marks):
    * use `cut -d ' '` to define the delimiter as a space (how items will be split)
    * use `cut -f 1,7` to define which fields to show (IP, page)
    * use `tr -d "/"` to "delete" (-d) / characters from the output
    * finally, only display lines that have "page.html" using grep
* <img width="325" height="35" alt="image" src="https://github.com/user-attachments/assets/745bae4f-d34c-401f-a824-e23ae020e54b" />
#### Deliverable-4: Create a function that is called pageCount. This function will return how many times each page was accessed. Share a screenshot of your script. Share a screenshot of your script running like the one below
* <img width="392" height="284" alt="image" src="https://github.com/user-attachments/assets/8bb5a11d-d443-4e3e-bf55-3bfec08dae6d" />

  * keeps the same variable file as before
  * first function getAllLogs gets all the logs as before, displays fields 1,4, and 7 (IP, page, and time)
  * second function pages cuts again to only extract the page (3 because now there is only 3 fields, not 7+)
  * third function countPages:
    * defines unique pages as pages accessed, sorted alphabetically/by similarity
    * then only displays unique pages using `uniq` with the `-c` flag to group and count lines if they match
    * `sort nr` then sorts in descending order (numeric sort, reverse highest to lowest)
* <img width="378" height="87" alt="image" src="https://github.com/user-attachments/assets/aa3b5053-09e6-49af-970a-fec6efc40d84" />