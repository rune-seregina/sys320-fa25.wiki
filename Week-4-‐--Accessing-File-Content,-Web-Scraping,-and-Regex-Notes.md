* Pt 1 File Content
  * `Get-Content` access a file content
  * `Select-String` returns line with specific content (grep?!)
  * Use them together:
    * <img width="561" height="55" alt="image" src="https://github.com/user-attachments/assets/578eef67-6ea1-4c3c-8755-0446c5fded64" />
  * `Get-ChildItem` is all files in a certain directory
    * <img width="682" height="178" alt="image" src="https://github.com/user-attachments/assets/640fa6e0-1c07-4c39-82e1-63ff4dbb00d1" />
  * `Select-String -NotMatch` returns loines that do not contain a string
  * String Object Functions
    * `.Split(" ");` split at each space in the document
      * <img width="505" height="344" alt="image" src="https://github.com/user-attachments/assets/351087d5-4ef9-407b-8463-3c11917fa12c" />
* Pt 2 Invoke-Web Request
  * Scraping links using `Invoke-WebRequest`
    * <img width="720" height="326" alt="image" src="https://github.com/user-attachments/assets/7f445b78-dee2-42a0-b609-bf4409933c71" />
    * "<a>" tags usually hold links and are scraped
      * <img width="682" height="47" alt="image" src="https://github.com/user-attachments/assets/1317521e-5d43-48f3-9c42-0c4657b4bc3e" />
  * Only scrapes outer text
    * <img width="673" height="83" alt="image" src="https://github.com/user-attachments/assets/38d57037-f30b-4d8d-9c71-08c27f1f4e4a" />
    * <img width="150" height="15" alt="image" src="https://github.com/user-attachments/assets/6de9f873-d711-4e6d-81ba-518ddb707cb4" />
    * <img width="617" height="108" alt="image" src="https://github.com/user-attachments/assets/e2d91afe-3287-493d-8514-898567e339fb" />
  * Example: scraping Amazon for products similar to "PowerShell"
    * <img width="712" height="387" alt="image" src="https://github.com/user-attachments/assets/363dfdea-5011-4926-aae6-cb758ab8acd8" />
    * <img width="715" height="237" alt="image" src="https://github.com/user-attachments/assets/e78b1fe8-03f1-4c3d-b541-4cdd3acefbfd" />
    * More concise version:
      * <img width="720" height="250" alt="image" src="https://github.com/user-attachments/assets/da876c81-bcbe-4c48-9d8a-624820638bd3" />
  * Scrape by elements
    * Example: Scraping by titles using span class
      * <img width="719" height="310" alt="image" src="https://github.com/user-attachments/assets/622bdc68-885e-4c35-80ef-30636de35bad" />
      * With a header:
        * <img width="720" height="227" alt="image" src="https://github.com/user-attachments/assets/e490da6c-f59c-49ce-816d-dc760a431b26" />
    * Now scrape for prices
      * <img width="715" height="286" alt="image" src="https://github.com/user-attachments/assets/314551b3-787e-4876-9df1-caef44b47f1f" />
* Pt. 3 ComObject
  * `Com-Object` program that does a little thing for you so you don't have to do it over and over
    * Ex: open a web page and navigate to it
      * <img width="720" height="330" alt="image" src="https://github.com/user-attachments/assets/30ee6d04-cfe2-4a1b-8637-b920b3e4cded" />
  * `(Com-Object).Quit` will close it
  * `$trs` open explorer and get all elements of tr tag and get length
    * <img width="394" height="29" alt="image" src="https://github.com/user-attachments/assets/31646014-5323-47bc-9f44-b218e11802b5" />
    * <img width="347" height="237" alt="image" src="https://github.com/user-attachments/assets/6cac3cc6-d8bd-4fbf-a941-63938b3085cc" />
    * `tds` are elements of `trs`. get all of them: (class code in this case)
      * <img width="715" height="334" alt="image" src="https://github.com/user-attachments/assets/d7822d1b-fa0b-4494-8a74-1124adb7d5a7" />
    * `pscustomobject` to format into rows and columns
      * <img width="698" height="243" alt="image" src="https://github.com/user-attachments/assets/5eb6a6a0-f6e7-4a76-9655-9b4457a7d4fb" />
    * Storing the table to start searching strings
      * <img width="600" height="282" alt="image" src="https://github.com/user-attachments/assets/e6608f00-ec8b-4ef6-b136-8e51d129e1d5" />
      * <img width="714" height="288" alt="image" src="https://github.com/user-attachments/assets/3a756521-cf93-4609-9924-3df4c94828e3" />
    * Expand number of dropdown
      * <img width="560" height="326" alt="image" src="https://github.com/user-attachments/assets/73a4e14d-96be-43ad-addc-5d99463f2c6f" />
  * <img width="715" height="409" alt="image" src="https://github.com/user-attachments/assets/0a3fae71-d105-4e09-9a70-174494e1afbb" />
  * <img width="633" height="163" alt="image" src="https://github.com/user-attachments/assets/8eeb7695-558e-4919-93a5-218b5e0564a6" />
  * <img width="682" height="311" alt="image" src="https://github.com/user-attachments/assets/edbf68bc-4b90-4d1b-a078-6b76d0a53246" />