Objective: <br></br>
The goal of this lab is to extend the existing Ubuntu Apache Logs script by adding a new function called countingCurlAccess.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Deliverable-1: Submit a screenshot of your script and submit a screenshot of your script working similar to the one below:).](#deliverable-1-submit-a-screenshot-of-your-script-and-submit-a-screenshot-of-your-script-working-similar-to-the-one-below)
---
#### Access Scripts for this Lab
* [lecture.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week10/lecture.bash)
---
* see [Week 10 - Ubuntu Apache Logs](https://github.com/rune-seregina/sys320-fa25/wiki/Week-10-%E2%80%90-Ubuntu-Apache-Logs) for more notes
#### Deliverable-1: Submit a screenshot of your script and submit a screenshot of your script working similar to the one below:
* <img width="384" height="30" alt="image" src="https://github.com/user-attachments/assets/c8e5a267-df7c-4c27-beb5-cb2e2852dc47" />
* <img width="345" height="248" alt="image" src="https://github.com/user-attachments/assets/e3bfdae6-054b-4f3b-89db-68366f7807b1" />

  * uses variable `file` which holds the path for access.log
  * updated `allLogs` from getAllLogs to include field 12, which contains the method of access for the web page (browser, curl, etc.)
  * called this field in function curls using `cut -f 4` since it became the fourth field of `allLogs`
    * only saved the lines containing the word "curl" using grep, and saved it in variable `curls`
  * used `uniq` and `sort` in function countingCurlAccess to count the number of times curl was used to access my website.
  * called all necessary functions, getAllLogs, curls, and countingCurlAccess to display `$uniqueCurls`