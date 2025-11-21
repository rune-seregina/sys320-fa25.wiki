**Objective:** <br></br>
Scrape a given web page for Champlain College class schedules using Bash scripting and parsing HTML.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Intro & Setup](#intro--setup)
    - [Deliverable-1: Do a little research and explain what the following lines of commands do (separately):](#deliverable-1-do-a-little-research-and-explain-what-the-following-lines-of-commands-do-separately)
    - [Deliverable-2: Fix the problem in Courses.bash problem and submit a screenshot of the contents of the courses.txt. It will be similar to this:](#deliverable-2-fix-the-problem-in-coursesbash-problem-and-submit-a-screenshot-of-the-contents-of-the-coursestxt-it-will-be-similar-to-this)
  - [assignment1.bash](#assignment1bash)
    - [Deliverable-3: Complete the TODO items in assignment1.bash and submit your code to GitHub. Share your link.](#deliverable-3-complete-the-todo-items-in-assignment1bash-and-submit-your-code-to-github-share-your-link)
---
#### Access Scripts for this Lab
* [week12webscraping](https://github.com/rune-seregina/sys320-fa25/tree/main/week13webscraping)
  * [assignment1.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week13webscraping/assignment1.bash)
  * [Courses.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week13webscraping/Courses.bash)
  * [courses.txt](https://github.com/rune-seregina/sys320-fa25/blob/main/week13webscraping/courses.txt)
---
#### Intro & Setup
* install xmlstarlet
  * `sudo apt-get install xmlstarlet`
* install curl
  * `sudo apt-get install curl`
* #### Deliverable-1: Do a little research and explain what the following lines of commands do (separately):
  * `xmlstarlet format --html --recover 2>/dev/null`
    * format specifies that we are formatting an XML document
    * option `--html` specifies the input is HTML
    * option `-r` for recover, meaning try to recover what is parsable
    * `2>/dev/null` just means don't print errors to terminal
  * `xmlstarlet select --template --copy-of "//html//body//div//div//table//tr"`
    * select specifies we want to select data or query/search XML documents
    * template is the template for querying XML documents 
      * `--copy-of` - print copy of XPATH expression
      * `--value-of` - print value of XPATH expression
* #### Deliverable-2: Fix the problem in Courses.bash problem and submit a screenshot of the contents of the courses.txt. It will be similar to this:
  * <img width="898" height="579" alt="image" src="https://github.com/user-attachments/assets/b866699c-ee1e-4c93-bb91-d12adef26b0c" />
***
#### assignment1.bash
* #### Deliverable-3: Complete the TODO items in assignment1.bash and submit your code to GitHub. Share your link.
* TODO 1: Make a function that displays all the courses in given location
  * `function displayCoursesofLoc() {`
    * creates a function called displayCoursesofLoc to display courses in a given location
  * `echo -n "Please input a location. Valid building names include JOYC, GBTC, MIC, WICK, FOST, FREE, CCM, SKFA, and BARN, followed by a space and a room number (eg. JOYC 310)"`
    * asks the user to input a location to check. lists all available locations and gives example input. `-n` means do not output the trailing newline.
  * `read locName`
    * reads the user input and saves to variable named locName
  * `echo "Courses in $locName :"`
    * echoes to confirm that user is searching for courses in the given location name
  * `cat "$courseFile" | grep "$locName" | cut -d';' -f1,2,5,6,7 | \`
    * cats the course file locations and greps for the location given
    * cuts the output by semicolons, and gets the first, second, fifth, sixth, and seventh fields
  * `sed 's/;/ | /g'`
    * uses sed to substitute semicolons to pipes in the output, globally
  * Output:
    * <img width="975" height="286" alt="image" src="https://github.com/user-attachments/assets/52168a99-06b7-4930-828c-7fdcc1a239b2" />
* TODO 2: Make a function that displays all the courses that has availability
  * `function displayAvailableCourses() {`
    * creates a function called displayAvailableCourses to display courses with open seats
  * `echo -n "Please input a course code to check availability (Example: SEC)"`
    * asks the user to input a course code, with an example
  * `read courseCode`
    * reads the user input and saves it to variable courseCode
  * `echo "Available courses in $courseCode :"`
    * echoes to confirm the user is searching for available seats in a given course code
  * `courses="$(cat $courseFile | grep $courseCode)"`
    * finds lines in $courseFile that have matches with $courseCode using grep and saves them to courses (so courses in the user given course code)
  * `echo "$courses" | while read -r line;`
    * echo courses, and read through line by line...
  * `do seats=$(echo "$line" | cut -d';' -f 4)`
      * find the number of available seats in each course with the user given course code by cutting by semi colons again, but this time extracting the fourth field (seats available)
  * `if [[ $seats -gt 0 ]]; then`
      * if the number of available seats is greater than zero for each class,
  * `echo "$line" | cut -d';' -f 1,2,3,4,5,6,7,8,9,10 | sed 's/;/ | /g'`
      * echo the class information of that class to the user including all the listed fields and cut out the semicolons for pipes instead
  * `fi` `done`
      * finishes the loops
  * Output
    * <img width="818" height="193" alt="image" src="https://github.com/user-attachments/assets/a9c370b7-e0fa-4e2d-b978-9457c229fc31" />