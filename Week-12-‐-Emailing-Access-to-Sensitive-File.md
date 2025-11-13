**Objective:** <br></br>
The objective of this lab is to learn to use Incron/Incrontab to send an email report when a sensitive file is accessed.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Intro & Setup](#intro--setup)
  - [Deliverable-1: Screenshot of the output of incrontab -l](#deliverable-1-screenshot-of-the-output-of-incrontab--l)
  - [Incron Syntax](#incron-syntax)
  - [Deliverable-2: Screenshot of the email you have received after accessing the file.](#deliverable-2-screenshot-of-the-email-you-have-received-after-accessing-the-file)
  - [access.bash](#accessbash)
---
#### Access Scripts for this Lab
* [week12](https://github.com/rune-seregina/sys320-fa25/tree/main/week12)
  * [access.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week12/access.bash)
---
#### Intro & Setup
* Install Incron
  * `apt-get install incron`
* Allow Root
  * `nano /etc/incron.allow`
  * `root`
* Use Incrontab to create a job
  * `incrontab -e`
#### Deliverable-1: Screenshot of the output of incrontab -l
* <img width="623" height="31" alt="{37B9323A-85EB-46E1-87C7-F1207023A35F}" src="https://github.com/user-attachments/assets/39712bc8-3ce4-436d-9ece-ae6c1b9a2f8e" />
#### Incron Syntax
* first: path to file to watch
  * `/home/champuser/week12/userlogs-1.bash`
* second: type of mask
  * `IN_ACCESS`
    * "file was accessed" (read)
* third: command to execute on trigger
  * `bash /home/champuser/week12/access.bash`
    * make sure access.bash is executable
* fourth: wildcard command specification
  * `$@` 
    * watch filesystem path
#### Deliverable-2: Screenshot of the email you have received after accessing the file.
* <img width="863" height="227" alt="{2D4B203B-0EF3-4EF8-975C-133D7EBC725B}" src="https://github.com/user-attachments/assets/360036f2-40f1-4098-bd81-8ad58712a8fd" />
#### access.bash
* `logfile="/home/champuser/week12/fileaccesslog.txt"`
  * define full path of log file so I don't have to keep typing it
* `emailfile="/home/champuser/week12/emailform2.txt"`
  * same for email file
*  `date=$(date)`
  * saves the current date to a variable to be printed for our log file access
* `echo "File was accessed $date" >> "$logfile"`
  * saves the current date with a message to the log file
* `echo "To: rune.seregina@mymail.champlain.edu" > "$emailfile"`
  * sets the "to" address in the email file
* `echo "Subject: Access" >> "$emailfile"`
  * sets the subject in the email file
* `echo "" >> "$emailfile"`
  * separates the subject from the body
* `cat "$logfile" >> "$emailfile"`
  * cats what I saved in the log file to be the email body
* `cat "$emailfile" | ssmtp rune.seregina@mymail.champlain.edu`
  * sends the email!