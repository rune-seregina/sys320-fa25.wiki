#### Curl
* obtain web pages with network communication tools
* then process information yourself
* `-s` means silent (no progress bar)
* retrieves raw HTML
* Basic GET request
  * `curl https://example.com`
* Save output to a file
  * `curl -o page.html https://example.com`
* Follow redirects
  * `curl -L https://bit.ly/demo`
* Send POST request with data
  * `curl -X POST -d "name=John&age=25" https://api.example.com/users`
* Send JSON data
  * `curl -X POST -H "Content-Type: application/json" -d '{"user":"alex","role":"admin"}' https://api.example.com/add`
  * `curl -H "Authorization: Bearer $TOKEN" https://api.example.com/data`
* Add authorization header
  * `-H` sets the Content-Type header (eg. "hey! I'm sending JSON with the header")
  * Authorization headers are because many APIs require authentication. Bearer $TOKEN is common,
* Display request and response headers
  * `curl -v https://example.com`
  * verbose mode helps with debugging
* Download multiple files
  * `curl -O https://example.com/file1.txt -O https://example.com/file2.txt`
#### Awk
* instead of writing complex parsing logic, use tools built for text processing
* <img width="653" height="236" alt="{AD9032A8-8456-41D0-BCD6-31221B7B6069}" src="https://github.com/user-attachments/assets/b7502775-c361-4a3f-acd5-13a881b705de" />
  * in this command, we curl a URL then pipe it to awk to only give us lines that contain "href"
* <img width="653" height="194" alt="{5090EDB5-FE91-45A5-A03B-55847B45EA2F}" src="https://github.com/user-attachments/assets/00ed3d75-e1c0-4afb-88fb-7e33d5c6ce2a" />
  * `-F'[><]'` sets the field separator (instead of separating by whitespace, separate by HTML tags)
  * `'/href/'` is a pattern match, only processing lines that contain the word href
  * `{print $3}` prints the third field after splitting
* Examples
  * Print all lines containing "error"
    * `awk '/error/ {print}' log.txt`
  * Print 2nd column from a CSV
    * `awk -F',' '{print $2}' data.csv`
  * Filter by numeric condition
    * `awk '$3 > 100 {print $1, $3}' report.txt`
#### Sed
* Awk is for extracting and filtering, sed is for transforming
* `Sed   -i   's/find/replace/g'   file.txt`
  * s means substitute (find and replace)
  * first part after \ is what you're "finding"
  * second part is what you're "replacing"
  * g means global, replace all occurrences per line not just the first one
  * i means "in-place", modify the file don't just print to screen  
* Examples
  * In-place replace with backup
    * `sed -i.bak 's/localhost/127.0.0.1/g' config.ini`
      * `-i.bak` enables in-place editing, but creates a backup copy of original file with extension .bak
  * Insert a line after match
    * `sed '/\[database\]/a host=127.0.0.1' settings.conf`
      * a is the append command, telling sed to insert the following text on a new line immediately after the line that matches the address/pattern
  * Comment out lines starting with #
    * `sed 's/^/#/' file.txt`
      * ^ is an anchor that matches the very beginning of a line so we can comment out every line in a script
  * Remove trailing whitespace
    * `sed 's/[[:space:]]*$//' data.txt`
      * `[[:space:]]*$` is the regex that matches whitespace
      * $ is an anchor that matches the very end of a line.
      * `//` is an empty replacement string
* <img width="649" height="190" alt="{40D964B1-BAC0-4383-B61B-F70CACF757E7}" src="https://github.com/user-attachments/assets/c518f1fa-deb5-4dd8-93e3-27ad8694645c" />
  *<img width="602" height="133" alt="{06BD7ED4-01E6-4FA1-BD58-5FBB460F3083}" src="https://github.com/user-attachments/assets/1a019a18-3537-428f-a197-34af5347a699" />
* <img width="641" height="232" alt="{47FA3F9A-3C45-4DBD-9A9F-66DB81741D85}" src="https://github.com/user-attachments/assets/6773af6c-df03-4ac9-8c30-8ed02b36c6e2" />