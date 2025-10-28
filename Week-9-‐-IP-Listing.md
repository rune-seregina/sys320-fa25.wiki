Objective: <br></br>
x
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - x
- Conclusion
  - [Troubleshooting](#troubleshooting)
---
#### Access Scripts for this Lab
* [week9](https://github.com/rune-seregina/sys320-fa25/tree/main/week9)
  * [iplist.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week9/iplist.bash)
  * [myip.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week9/myip.bash)

#### Deliverable-1: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="536" height="176" alt="{23BB2A4D-2278-4A9B-BDF8-434E5C5A93B5}" src="https://github.com/user-attachments/assets/f04e88fa-26ed-4c20-97f7-02ef405fc70c" />
  * Code:
    * `[ $# -ne 1 ] && echo "Usage: $0 <Prefix>" && exit 1`
      * explanation
    * `prefix=$1`
      * explanation
    * `for i in {1..254}`
      * explanation
    * `do`
      * explanation
    * `ping -c 1 "$prefix.$i" | grep -o  "64 bytes from $prefix.$i" | \`
      * explanation
    * `grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"`
      * explanation
    * `done`
      * explanation
* Show the script running without any input given
  * <img width="339" height="26" alt="{B82B8DE2-5532-4B25-A94B-A833F5797915}" src="https://github.com/user-attachments/assets/33890841-d0cb-48a6-89a6-88d5f01a72ac" />
* Show the script running with proper input provided
  * <img width="376" height="332" alt="{A32347E7-876C-432B-9EBF-22D50C5F8155}" src="https://github.com/user-attachments/assets/e2b19e3d-717a-4404-8be6-5c78611fc77f" />
#### Deliverable-2: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="371" height="55" alt="{B1F45E96-905E-43E5-A5D3-A4662ECDE271}" src="https://github.com/user-attachments/assets/806b4855-3f6b-41bf-9a38-297a159e9425" />
* Show the script running with an input that is less than 5 characters
  * <img width="374" height="40" alt="{E8075561-3232-4432-BE98-0CFDAD5B28FE}" src="https://github.com/user-attachments/assets/234eaa2d-d2ee-4f83-8463-db01a9c650be" />
#### Deliverable-3: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="369" height="64" alt="{3358A525-E1E0-4010-B784-B9281F5130FE}" src="https://github.com/user-attachments/assets/9e0176a7-05ad-474b-bf30-e15b5188923f" />
  * Code:
    * `[ ${#1} -lt 5 ] && \`
    * `printf "Prefix length is too short\nPrefix example: 10.0.17\n" && \`
    * `exit 1`
* Show the script running and listing active IP addresses (and only IP addresses for each line)
  * <img width="404" height="250" alt="{616FEEB6-5DDF-409D-8955-CA37C4002143}" src="https://github.com/user-attachments/assets/0a1b06d8-3fff-466c-8cc2-82e235c00942" />