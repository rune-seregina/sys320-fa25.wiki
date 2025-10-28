Bash Comments: <br></br>
* `#` OR
* : ' '
  * <img width="373" height="112" alt="{825AC6AB-1E8D-45D4-9224-487980C0E568}" src="https://github.com/user-attachments/assets/44ea553d-84c8-453b-af5f-6383bf682f13" />
Variables:
* shell variables should be in quotation marks, or else the shell will expand the variable, aka replace the variable with its value
  * <img width="443" height="133" alt="{6580F89F-B6AC-414B-B82F-700042A42D0B}" src="https://github.com/user-attachments/assets/7959eb9c-8351-429b-baaa-c416770e18dd" />
* ' ' indicates literal value
* no quotes: expands variable
* double quotes: still variable expansion, but preserve spaces and special characters
* single quotes: means literal
* double quotes and curly brackets: help clearly define where a variable name begins and ends
  * <img width="238" height="343" alt="{33B3EB1A-4504-4456-B1BE-3AF1AF2CDF28}" src="https://github.com/user-attachments/assets/e86bb306-3d3e-4217-b25e-0562f49298ca" />
* when assigning variables, there cannot be spaces, it needs to be touching
* opening and closing parentheses tell bash to run as a command and save value as variable i
* variable i is assigned a value with the = operator without spaces
* `=$( )` runs the command inside brackets and returns result to the variable
  * <img width="403" height="132" alt="{37B95423-148D-4D79-9EA2-8D86667FD8E8}" src="https://github.com/user-attachments/assets/83856c3a-623e-4603-a25c-0d8f84d82857" />
* <img width="802" height="413" alt="{9EE38BD8-C0C3-4D35-A8B1-6B76C9955B02}" src="https://github.com/user-attachments/assets/07d713fc-5589-4804-b067-9d3fd12043d6" />

  * `-o` is only match (only match the regex)
  * shows that "$i" or "${i}" is better as it can seperate IPs so we can ping later
* <img width="785" height="397" alt="{0AF0C5AB-AAC3-457A-A256-35FCD9A4C96E}" src="https://github.com/user-attachments/assets/af681148-7932-478e-831b-dc7910380b6b" />

  * ping no work on whole list :(
* <img width="562" height="311" alt="{0B17D47D-BF15-4FEE-AEFD-15FC64A6883A}" src="https://github.com/user-attachments/assets/37a1accf-c3f2-4fe6-815e-68a84bdad82e" />
* <img width="762" height="313" alt="{976DF3C7-0832-46DE-BD4F-E311D54C914D}" src="https://github.com/user-attachments/assets/c25ae800-13bd-4c25-b6a7-224aaccf765a" />

  * use "head" to get first item in list instead of trying to interpret whole list at once
Bash user input:
* "echo" prints output on a new line by default
* "-n" option omits trailing newlines
* "read" gets user input
  * <img width="489" height="285" alt="{A22D8F85-559E-4722-90F3-4F653CE36CEB}" src="https://github.com/user-attachments/assets/c3a584da-af13-470b-864f-a025137d9bdb" />
Bash If/If file exists:
* "if" uses double square brackets (single brackets also work, but don't support comparison operators)
  * <img width="493" height="106" alt="{7AA2D0FF-DC70-42B9-932A-291037D0DE41}" src="https://github.com/user-attachments/assets/1f1007d1-0748-4b9b-8d09-97d26ca95ba0" />
  * <img width="729" height="177" alt="{60664B4D-CBE2-4585-9F2D-F322F0829062}" src="https://github.com/user-attachments/assets/bea656fe-6ccd-42ae-863f-7333997696b2" />
* if supports the structure:
  * Condition
  * Then
  * Elif
  * Then
  * Else
  * Fi
* <img width="506" height="324" alt="{2E50A855-1D62-4F52-A5B3-F5FCAF35E837}" src="https://github.com/user-attachments/assets/f1b0614c-f5ca-4c58-9a0e-bb43cd6571fb" />
Command Line Arguments:
* <img width="658" height="502" alt="{ABFC0AE0-3E8B-4957-8FEF-01D546F02A40}" src="https://github.com/user-attachments/assets/d4e09aec-b940-48de-8376-9506b3ef214d" />
* <img width="710" height="462" alt="{00FFB4D3-5EB1-4551-B1D4-21359574AF84}" src="https://github.com/user-attachments/assets/a8e7c73f-58ea-4289-bf1f-3f613eb96ea2" />
