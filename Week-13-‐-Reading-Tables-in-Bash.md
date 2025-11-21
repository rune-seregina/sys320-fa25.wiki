**Objective:** <br></br>
Write a script that scrapes the given website and merges the tables in the output.
***
**Table of Contents**
- Intro
  - [Access Scripts for this Lab](#access-scripts-for-this-lab)
- Technical Content
  - [Intro & Setup](#intro--setup)
  - [assignment.bash](#assignmentbash)
---
#### Access Scripts for this Lab
* [assignment.bash](https://github.com/rune-seregina/sys320-fa25/blob/main/week13webscraping/assignment.bash)
---
#### Intro & Setup
* Assignment.html looks like this
  * <img width="441" height="721" alt="image" src="https://github.com/user-attachments/assets/6ba7b2c0-b4bf-43a3-b8a2-df9e169ace22" />
  * how can we manually process this into usable results in Bash?
***
#### assignment.bash
* `link="10.0.17.6/Assignment.html"`
  * stores the URL of the HTML page I want to scrape
* `raw=$(curl -sL "$link" | \`
  * accesses the webpage silently `-s` and follows redirects `-L` using curl, then pipes the HTML into the next command
* `awk -F"[><]" '/td/' | \`
  * splits HTML on < and > and prints only lines containing `td` (table cell data)
* `sed 's/<\/tr>//g' | \`
  * removes all `</tr>` closing table-row tags (replaces them with the empty `//`)
* `sed -e 's/&amp;//g' | \`
  * removes HTML entity `&amp;`
* `sed -e 's/<tr>//g' | \`
  * removes all `<tr>` opening table-row tags
* `sed -e 's/<td[^>]*>//g' | \`
  * removes `<td>` tags, including any attributes inside them.
* `sed -e 's/<\/td>//g' | \`
  * removes all `</td>` closing table-cell tags
* `sed 's/\t//g')`
  * removes any tab characters from the scraped data
* `echo "$raw" > table.txt`
  * writes the cleaned table output into table.txt
* `sed -i '1d' table.txt`
  * deletes the first line of the file in-place (said something like `<table><tr><td>` and I didn't need it)
* `tr -d '\r' < table.txt > table_clean.txt`
  * Removes any Windows-style carriage returns (\r) and writes the cleaned output to a new file (this was causing me sooo many errors because I didn't realize they were there until I used `cat -A` and realized they needed to be removed.
* `mv table_clean.txt table.txt`
  * replaces the original file with the cleaned version after removing return characters
* `temp=$(sed -n '1p;3p;5p;7p;9p' table.txt)`
  * extracts temperature values by printing lines 1,3,5,7,9
* `times=$(sed -n '2p;4p;6p;8p;10p' table.txt)`
  * extracts time values by printing lines 2,4,6,8,10
* `pressure=$(sed -n '11p;13p;15p;17p;19p' table.txt)`
  * extracts pressure values by printing lines 11,13,15,17,19
* `paste -d ' ' <(printf '%s\n' "$pressure") <(printf '%s\n' "$temp") <(printf '%s\n' "$times")`
  * combines the three columns (pressure, temp, time) side-by-side separated by spaces, producing a final aligned table
  * [more about paste](https://www.geeksforgeeks.org/linux-unix/paste-command-in-linux-with-examples/)
* Output:
  * <img width="367" height="89" alt="image" src="https://github.com/user-attachments/assets/fffd70e8-7c8e-44a5-8e1e-e82d1c9f8a68" />