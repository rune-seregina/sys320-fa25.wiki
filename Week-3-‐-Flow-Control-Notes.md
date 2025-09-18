* If/Else and Switches
  * <img width="324" height="142" alt="{3123EB02-6FA5-4047-A4DB-996F363249F4}" src="https://github.com/user-attachments/assets/aa6e725a-1432-4a33-b2e7-e46f5824ef95" />
  * <img width="267" height="64" alt="{A18B7729-5787-4098-B115-033A48B59E0D}" src="https://github.com/user-attachments/assets/7f3d4926-0ee0-4214-8c8e-3b3979b94eb2" />
  * Switches
    * `-gt` greater than
    * `-ge` greater than or equal to
    * `-lt` less than
    * `-le` less than or equal to
* Checking empty/null
  * `$null` is a reserved variable of empty
  * <img width="387" height="93" alt="{659F5809-E881-48B3-A419-9EA2576A9F0B}" src="https://github.com/user-attachments/assets/2c153573-cac2-411c-a6b7-22398e257a56" />
    * if notepad "not equal to null" show notepad processes
* String comparisons with -like
  * `-ilike` case insensitive
  * `-like` is also case insensitive by default
  * `-clike` is case sensitive
* Wildcard characters
  * `*` matches zero or more characters
    * <img width="224" height="46" alt="{9FA9DD41-9B7B-4148-8502-C0B7D7974499}" src="https://github.com/user-attachments/assets/575d9e3b-b9be-4127-80e4-1b496713e2c8" />
  * `?` matches one character in a specific position
    * <img width="216" height="40" alt="{2DA71CB6-1D07-4DE7-844B-D4B1CD535976}" src="https://github.com/user-attachments/assets/c53e6ad8-7f63-4ac8-bf50-e10348136182" />
  * " `* " matches any character as a literal asterisk
    * <img width="209" height="47" alt="{C45C1CC0-B30C-4F72-93ED-DC6CE70A41A6}" src="https://github.com/user-attachments/assets/daeac50c-24e3-4aeb-a058-62a00191e4cc" />
  * `[]` matches a range of characters
    * <img width="292" height="42" alt="{37EB9731-2B2D-40ED-A5F9-CD46DB576C65}" src="https://github.com/user-attachments/assets/d1e6aa4a-c829-48b8-8f01-d511c085efc0" />
  * `[]` matches specific characters
    * <img width="255" height="40" alt="{D60A9F82-06F9-4863-A133-FC202DBDCA8D}" src="https://github.com/user-attachments/assets/03230431-2664-40e0-88ed-43fc9b227f1f" />
* Regex & `-match`
  * `-match` checks if a string contains regex
    * <img width="368" height="187" alt="{08C8AA9C-1873-4E91-89E7-8BB60B145E8A}" src="https://github.com/user-attachments/assets/9bb082c5-2fd5-4821-84a5-020fe1813f22" />
  * `contains` checks if a value is in a collection
    * <img width="284" height="268" alt="{1F9566BD-2642-495C-8B62-23576BBDF01C}" src="https://github.com/user-attachments/assets/9c2a807a-3224-446a-980d-c3813c47f591" />
***
* Arrays
  * `@` defines arrays and collections
  * `count` gives a number of elements, is a property of the array
    * <img width="331" height="168" alt="{2D6FFF09-D7B3-484E-B202-A2D11FF0573B}" src="https://github.com/user-attachments/assets/c8eae4cd-9cbd-4422-b761-cbeb5cdaf9cb" />
    * <img width="410" height="244" alt="{153D5B00-57E0-44D3-8EE4-DA806A154570}" src="https://github.com/user-attachments/assets/fcd343e4-dd2f-42a1-b419-12fe60f3f1b7" />
  * Strings and arrays can be defined with Write-Output
    * <img width="282" height="131" alt="{D25378CF-E85C-4721-9EC3-C50914167964}" src="https://github.com/user-attachments/assets/34c143f5-1353-40b7-8cf4-122fc3f74651" />
    * <img width="318" height="43" alt="{2DE41CBE-9C4E-4007-B4B7-8C13CEC0B46A}" src="https://github.com/user-attachments/assets/49d3e0e8-f4e0-4ce5-889b-c536f0e0b055" />
* Array Access examples
  * <img width="269" height="153" alt="{5463B58A-06BA-40C0-A071-C55A30889FDC}" src="https://github.com/user-attachments/assets/17f579ee-354b-42d8-8bdd-da56b8ce7ad4" />
  * <img width="238" height="173" alt="{BF573AD4-1A7F-4584-9034-82D07A8336E8}" src="https://github.com/user-attachments/assets/78e2b380-0c5f-4c98-bb97-e52d49a6b7fc" />
  * <img width="274" height="66" alt="{3DA44DFF-35A6-45F7-B80A-58D209F0B11B}" src="https://github.com/user-attachments/assets/41cbe436-9a6c-406a-b8e2-8ee18cc14620" />
* Updating items
  * <img width="355" height="150" alt="{D365DCA4-2CEF-48F4-B6E8-DCA6AE48016F}" src="https://github.com/user-attachments/assets/61ecc204-13a3-4560-9310-451e87bec929" />
  * `-join`
    * <img width="216" height="197" alt="{3ABCB475-B4F0-4AE4-A29C-81D62B0525AA}" src="https://github.com/user-attachments/assets/aca4d247-1b3a-4604-af32-d129eb67d5d3" />
  * `contains` and `in`
    * <img width="186" height="157" alt="{63764B99-FA1F-4824-AFF5-ECCA71F34005}" src="https://github.com/user-attachments/assets/a646d658-d2e3-4630-83a9-63f137c5b637" />
  * `[pscustomobject]`
    * <img width="370" height="255" alt="{C27B6BBB-BA78-45CE-B3B7-66D4B25ED101}" src="https://github.com/user-attachments/assets/5889f206-2fc5-45d0-b5db-7b5e85f1d3c9" />
***
* Functions
  * <img width="505" height="256" alt="{A89B61F9-7547-4F6A-8729-CCD0D6F73651}" src="https://github.com/user-attachments/assets/b53e0d5b-bf98-46f6-a78b-edf383e31d87" />
  * <img width="501" height="241" alt="{D16AA364-909F-4A52-838C-AAB5E2C87F7D}" src="https://github.com/user-attachments/assets/4dc4f799-b168-4711-8254-11060e9197dc" />
  * Dot notation helps call functions from other script files
    * <img width="315" height="35" alt="{631C9625-DED2-4450-B6F7-BA696783A602}" src="https://github.com/user-attachments/assets/5f570ae2-1e62-48ac-beca-4dffdb99470c" />
