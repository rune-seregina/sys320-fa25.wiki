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
      * `--value-of - print value of XPATH expression
* #### Deliverable-2: Fix the problem in Courses.bash problem and submit a screenshot of the contents of the courses.txt. It will be similar to this:
  * <img width="898" height="579" alt="image" src="https://github.com/user-attachments/assets/b866699c-ee1e-4c93-bb91-d12adef26b0c" />
