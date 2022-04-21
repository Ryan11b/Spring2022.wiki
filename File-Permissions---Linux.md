### File Permissions in Linux

In this lab we learned how to add and remove permissions to files in Linux as well as change the owner and group of the file.

### Commands
* ```ls -l``` : Shows directory and permissions for User/Group/Anyone
* ```chmod``` : Change Mode
* ```chown``` : Change Owner
* ```chgrp``` : Change Group
* ```u``` : User 
* ```g``` : Group
* ```r``` : Read
* ```w``` : Write
* ```x``` : Execute
* EX: Give user read permission: ```chmod u+r file.txt```
* EX: Remove group execute permission: ``` chmod g-x file.txt```
* EX: Change owner of file to root: ```sudo chown root file.txt```
* EX: Change group to games: ``` sudo chgrp games file.txt```


