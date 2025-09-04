* Noun-verb pairings
  * verb identifies action
  * noun identifies resource on which to perform action
* Properties are members of the class that contain data
  * different objects have different properties
  * <img width="331" height="185" alt="{B109A60F-96B4-488E-B6FA-03D9A2CD5807}" src="https://github.com/user-attachments/assets/5ba0305f-8a39-4514-9bc6-5ab9a68523bf" />
  * Get-Member cmdlet gets the properties of the object
  * the "object" Process returned from "Get-Process cmdlet has a property called ProcessName (string type property
* Extended Properties
  * ScriptProperty - property defined by script language, value is output of a script
  * AliasProperty - defines a new name for an existing property
  * NoteProperty - defines a property that has a static value
* cmdlet properties
  * default view of cmdlet probably doesnt include every property
  * Select lets you see the properties you want
  * <img width="459" height="161" alt="{5A075D4C-6871-4C64-847A-65819683F4DE}" src="https://github.com/user-attachments/assets/bd27f9c3-5e99-48f4-912f-9e2348ecc51e" />
  * a star/asterisks shows all, `Select *`
* cmdlet Method
  * set of instructions that specify an action on an object
  * eg. Kill method for a Process object to terminate a process
  * Check if notepad is running
    * $notepad = Get-Process notepad (the variable now holds the process gotten by the command)
    * $notepad.Kill()
* Methods belong to objects not returned by a cmdlet
  * `"This is a CSI-230 Course".Replace("CSI-230, "SYS-320")`
* Cmdlets return a list of objects, list has methods and properties
  * $processes = Get-process
  * $Processes.Count
  * 92
* Where-Object
  * $PSItem variable and its alias, $_ (automatic variable representing each object passed to the Where-Object cmdlet)
  * `Get-Process } Where-Object { $_.Name -ilike "notepad" }`
  * <img width="507" height="263" alt="{8E3F4491-EEA2-4F37-AC48-E83E8C29FE14}" src="https://github.com/user-attachments/assets/05ed8647-7be1-47f5-9500-84167f0d3bb5" />
  * <img width="501" height="269" alt="{86A53C1E-9DA9-49F6-B57D-2A23ACE44A60}" src="https://github.com/user-attachments/assets/488cd147-3726-4fa5-90a4-ea487ca9b587" />
* Custom Attributes/property for each Output ("NickName")
  * <img width="504" height="263" alt="{C87F6F30-A442-4EA4-AF97-DCE89B54C25F}" src="https://github.com/user-attachments/assets/8989c58f-1819-4421-b640-922a11aa1aec" />
* PowerShell switches ( - )
  * controls the flow of execution within your scripts
  * <img width="418" height="40" alt="{B68E2631-60D7-4BBC-A333-FE4F36831AF3}" src="https://github.com/user-attachments/assets/c2f0f679-a753-493e-b11c-f10069cd7190" />
* Help
  * gets information, help `*service*` could help you get a list of items on help that contain the word service
* Formatting commands (turnication)
  * Format-Table -Autosize -Wrap

