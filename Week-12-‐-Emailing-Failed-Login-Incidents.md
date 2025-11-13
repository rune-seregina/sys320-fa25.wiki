**Objective:** <br></br>
The objective of this lab is to automate the process of monitoring failed login attempts on a Linux system and send periodic email reports containing this information using ssmtp and a scheduled cron job.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Intro & Setup](#intro--setup)
  - [Deliverable-1: Share a screenshot of your successful email attempt. Like this one:](#deliverable-1-share-a-screenshot-of-your-successful-email-attempt-like-this-one)
  - [Deliverable-2: Todo - 1 from userlogs.bash](#deliverable-2-todo---1-from-userlogsbash)
  - [Deliverable-3: Todo - 2 from userlogs.bash](#deliverable-3-todo---2-from-userlogsbash)
  - [Deliverable-4: Screenshot of scheduled task listed with "crontab -l"](#deliverable-4-screenshot-of-scheduled-task-listed-with-crontab--l)
  - [Deliverable-5: Screenshots of received emails that match to the scheduled task listed.](#deliverable-5-screenshots-of-received-emails-that-match-to-the-scheduled-task-listed)
---
#### Access Scripts for this Lab
* [week12](https://github.com/rune-seregina/sys320-fa25/tree/main/week12)
  * [userlogs-1.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week12/userlogs-1.bash)
  * [emailform.txt](https://github.com/rune-seregina/sys320-fa25/blob/main/week12/emailform.txt)
---
#### Intro & Setup
* Install ssmtp
  * `sudo apt-get update`
  * `sudo apt-get install ssmtp`
* ssmtp config
  * `sudo nano /etc/ssmtp/ssmtp.conf`
    * `root=rune.seregina@mymail.champlain.edu`
    * `mailhub=smtp.gmail.com:587`
    * `AuthUser=rune.seregina@mymail.champlain.edu`
    * `AuthPass=[redacted]`
    * `UseSTARTTLS=Yes`
* send test email
  * `echo "To: rune.seregina@mymail.champlain.edu" > emailform.txt`
  * `echo "Subject: Security Incident" >> emailform.txt`
  * `echo "Test" >> emailform.txt`
  * `cat emailform.txt | ssmtp rune.seregina@mymail.champlain.edu`
#### Deliverable-1: Share a screenshot of your successful email attempt. Like this one:
* <img width="529" height="87" alt="{8D19199E-7CD8-4FC3-9BE8-F0E9F4F31DBA}" src="https://github.com/user-attachments/assets/f31ccda0-a453-4a00-89b6-8c77796da7e3" />
#### Deliverable-2: Todo - 1 from userlogs.bash 
* <img width="675" height="112" alt="{E49880AC-4CE7-419C-B826-2CC816383F49}" src="https://github.com/user-attachments/assets/f436ebd2-6f2c-4ba6-ba8f-6759afb8bc86" />

  * `function getFailedLogins(){`
    * used to get the failed logins to then append to emailform.txt as the body
    * `failedLogLines=$(cat "$authfile" | grep "authentication failure" | cut -d ' ' -f 1,2,3,7,8,16 | tr -d ';')`
      * gets contents of `$authfile` (/var/log/auth.log) and greps lines that contain "authentication failure" (defines what counts as a failed login). I chose to keep fields 1,2,3,7,8,16 using cut (month, day, year, time, "authentication, "failure" and the user). I also trimmed the semicolon after the log type using `tr`
* <img width="342" height="81" alt="{1A60E68A-4147-42A0-8203-DFC8D9843F1A}" src="https://github.com/user-attachments/assets/f19e6891-e6c0-4e0c-bb35-2d4ed15678d7" />
#### Deliverable-3: Todo - 2 from userlogs.bash
* <img width="421" height="114" alt="{C37078D3-B96C-4A88-836D-CA1BA15FE15C}" src="https://github.com/user-attachments/assets/cfc6fe3a-156b-4cac-9cbd-0210de907dbf" />

  * `echo "To: rune.seregina@mymail.champlain.edu" > emailform.txt`
    * defines who the email is sent to
  * `echo "Subject: Logins" >> emailform.txt`
    * defines the subject
  * `echo "" >> emailform.txt`
    * needs a space between the subject line and body or it will be blank
  *  `getFailedLogins >> emailform.txt`
    * saves the output of the getFailedLogins function as the body of the email
  * `cat emailform.txt | ssmtp rune.seregina@mymail.champlain.edu`
    * sends the actual email!
* <img width="636" height="229" alt="{FC586EEE-20C7-490C-A365-F523A22FA092}" src="https://github.com/user-attachments/assets/73055271-92a0-4538-a41a-805434f7f7e8" />
#### Deliverable-4: Screenshot of scheduled task listed with "crontab -l"
* <img width="408" height="48" alt="{5FE9CD09-A882-4F53-BDC4-E2F903689651}" src="https://github.com/user-attachments/assets/932501fa-3604-4fb2-99ce-38a99ab3cc32" />
#### Deliverable-5: Screenshots of received emails that match to the scheduled task listed.
* <img width="477" height="215" alt="{DCAA273A-4B7B-4F62-9196-641910839B07}" src="https://github.com/user-attachments/assets/93d99545-76a0-4179-a7de-a407519e93fa" />