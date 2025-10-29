Objective: <br></br>
To develop a Bash script that extracts and displays the system’s IP address using Linux command-line utilities.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Deliverable-1: Write a bash scrip that runs "ip addr" and applies pipes and filters on the output to only display the IP address](#deliverable-1-write-a-bash-scrip-that-runs-ip-addr-and-applies-pipes-and-filters-on-the-output-to-only-display-the-ip-address)
---
#### Access Scripts for this Lab
* [myip.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week9/myip.bash)
---
#### Deliverable-1: Write a bash scrip that runs "ip addr" and applies pipes and filters on the output to only display the IP address
* <img width="467" height="29" alt="{2DD2512B-23A8-42A7-84CC-6A40D49A3934}" src="https://github.com/user-attachments/assets/75e5bdfc-ac8c-4016-914d-445e61ed3bad" />

  * Code:
    * `ip addr |`
      * the regular Linux command for retrieving all IP addresses associated with interfaces, but the output is wordy and includes default gateway, loopback address, etc.
    * `grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" |`
      * to clean the output, I first extract all IP addresses from the output using grep and the IP address regex.
    * `sed -n '2p'`
      * the 2nd grep line is the correct one that I am looking for: the IP address associated with my computer
  * Output:
    * <img width="323" height="28" alt="{147C525C-71BC-4970-B199-D309F968571F}" src="https://github.com/user-attachments/assets/12527769-827e-40d4-b948-98b7fd4422b1" />