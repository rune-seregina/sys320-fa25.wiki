Objective: <br></br>
To create and test a Bash script that scans a specified IP address range to identify active hosts.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Deliverable-1: Complete the script above. Share screenshots that are similar to the ones above.](#deliverable-1-complete-the-script-above-share-screenshots-that-are-similar-to-the-ones-above)
  - [Deliverable-2: Complete the script above. Share screenshots that are similar to the ones above.](#deliverable-2-complete-the-script-above-share-screenshots-that-are-similar-to-the-ones-above)
  - [Deliverable-3: Complete the script above. Share screenshots that are similar to the ones above.](#deliverable-3-complete-the-script-above-share-screenshots-that-are-similar-to-the-ones-above)
---
#### Access Scripts for this Lab
* [iplist.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week9/iplist.bash)
---
#### Deliverable-1: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="536" height="176" alt="{23BB2A4D-2278-4A9B-BDF8-434E5C5A93B5}" src="https://github.com/user-attachments/assets/f04e88fa-26ed-4c20-97f7-02ef405fc70c" />
  * Code:
    * `[ $# -ne 1 ] && echo "Usage: $0 <Prefix>" && exit 1`
      * square brackets for conditionals
      * `$` on its own is a variable expansion indicator or a positional parameter (argument passed through script)
      * `$#` means the number of positional parameters. so if there is 0 positional parameters, tell the user that they need to type in a prefix (using echo) and exit the code with exit 1 (exit due to a problem)
    * `prefix=$1`
      * assigns variable named "prefix" to positional parameter 1 (so whatever the user types in)
    * `for i in {1..254}`
      * iterate over all numbers in the `{}` (number expansion). In this case I'm iterating over all numbers that might appear after a /24 prefix, which is 1-254 excluding the network address and broadcast address.
    * `do`
      * marks the beginning of the command block that will be executed repeatedly within a loop construct
    * `echo "$prefix.$i"`
      * prints each IP address with the user given prefix followed by 1-254 as specified in the previous line. 
    * `done`
      * marks the end of a code block within a loop construct, such as for, while, or until loops
* Show the script running without any input given
  * <img width="339" height="26" alt="{B82B8DE2-5532-4B25-A94B-A833F5797915}" src="https://github.com/user-attachments/assets/33890841-d0cb-48a6-89a6-88d5f01a72ac" />
* Show the script running with proper input provided
  * <img width="376" height="332" alt="{A32347E7-876C-432B-9EBF-22D50C5F8155}" src="https://github.com/user-attachments/assets/e2b19e3d-717a-4404-8be6-5c78611fc77f" />
#### Deliverable-2: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="371" height="55" alt="{B1F45E96-905E-43E5-A5D3-A4662ECDE271}" src="https://github.com/user-attachments/assets/806b4855-3f6b-41bf-9a38-297a159e9425" />
  * Code:
    * `[ ${#1} -lt 5 ] && \`
      * conditional expression contained in square brackets
      * if the first positional parameter is less than 5 , THEN (backslash is for line continuation)
    * `printf "Prefix length is too short\nPrefix example: 10.0.17\n" && \`
      * print the format for the prefix length (and exit, not pictured)
* Show the script running with an input that is less than 5 characters
  * <img width="374" height="40" alt="{E8075561-3232-4432-BE98-0CFDAD5B28FE}" src="https://github.com/user-attachments/assets/234eaa2d-d2ee-4f83-8463-db01a9c650be" />
#### Deliverable-3: Complete the script above. Share screenshots that are similar to the ones above. 
* Show the script
  * <img width="369" height="64" alt="{3358A525-E1E0-4010-B784-B9281F5130FE}" src="https://github.com/user-attachments/assets/9e0176a7-05ad-474b-bf30-e15b5188923f" />
  * Code:
    * `ping -c 1 "$prefix.$i" | grep -o  "64 bytes from $prefix.$i" | \`
      * pings all IP addresses that fit the format (user given prefix).1-254 as specified in previous lines. only save the lines to the user that contain "64 bytes from (IP address)" (signifies a successful ping)
    * `grep -o -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"`
      * from the lines of successful pings, only extract the IP addresses using regex
* Show the script running and listing active IP addresses (and only IP addresses for each line)
  * <img width="404" height="250" alt="{616FEEB6-5DDF-409D-8955-CA37C4002143}" src="https://github.com/user-attachments/assets/0a1b06d8-3fff-466c-8cc2-82e235c00942" />