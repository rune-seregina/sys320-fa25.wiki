#### 3. Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.
* <img width="656" height="527" alt="image" src="https://github.com/user-attachments/assets/36a9eabf-f2db-41a3-8f5f-008956eb8c1e" />
#### Call the function from another script file (using dot notation) and print the returned table to make sure it is working.
#### Lets improve on it. Days property does not seem very standard. We can turn it to an array by a translator function. Write a translator function where your first function is.
* A. Takes the table returned from the first function
* B. Replaces Days property with an actual array of days
* C. Returns the renewed table
  * <img width="569" height="495" alt="image" src="https://github.com/user-attachments/assets/f8fcd42a-9d66-4606-8279-f6f01de71a91" /> 
#### Lets start the queries:
  * i) List all the classes of the instructor Furkan Paligu
    * <img width="716" height="550" alt="image" src="https://github.com/user-attachments/assets/cb392971-7e98-41d5-9854-59724934d650" />
  * ii) List all the classes of JOYC 310 on Mondays, only display Class Code and Times. Sort by Start Time (I did Thursday instead lol oops!!!)
    * <img width="824" height="219" alt="image" src="https://github.com/user-attachments/assets/1d6fe844-b425-4815-bc13-e21db6c4550d" />
