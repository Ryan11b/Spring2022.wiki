## Today we used VMware Horizon to connect to a virtual machine inside Champlains network in order to remote dekstop into a physical system in the cyber.local domain. I personally didn't run into any problems with this lab, I've done similar things in other classes so the concept wasn't new to me. I made a detailed guide on how to access everything again in the future and tried to add some things in there that I saw other people were struggling with in the chat in class. 

**Accessing Viewportal**

* [Viewportal](viewportal.champlain.edu)
* Use Champlain credentials to log in
* This will bring you to your VM's

![viewportal](https://user-images.githubusercontent.com/78172218/150414849-4929f652-1592-4d90-9e80-77901f87eb40.JPG)

* For this lab we used Remote Student VDI
* You should now be logged into a virtual windows system inside of champlain's network

**Connecting to our Skiff Workstations**

* We were assigned skiff workstations by their hostnames, but in order to access the workstation via remote desktop we need to know its IP address
* In order to find the IP address we can simply ping the hostname 
* ```ping skiff100-05.cyber.local```

![ping](https://user-images.githubusercontent.com/78172218/150415690-9fb3b4f4-67c9-450f-9b64-82397628dcc9.JPG)

* Now that we have our IP address we can use Remote Desktop Connection to access our workstation

![remote1](https://user-images.githubusercontent.com/78172218/150415962-e0e684a1-1d08-47ba-8ab6-72d5175863a6.JPG)

* The credentials that we use in order to access our workstation is different then those that we used to access VMware Horizon. Make sure that you are using Cyber.local credentials and not Champlain credentials.
* It's also important that we make sure that the username field reflects that we are trying to access the cyber domain and not champlain. We do this by having cyber\ before our username, so in my case my username would look like cyber\ryan.harvey
* The computer field is our workstations IP address
 
![remote2](https://user-images.githubusercontent.com/78172218/150416022-3d91cf54-da68-4ae1-993a-72f8d50beec9.JPG)

* Now we use our CYBER credentials to access our workstation

![remote 3](https://user-images.githubusercontent.com/78172218/150416030-c360a202-ed17-4734-8b58-eb9e49d5f1b9.JPG)

* After successful login you should be looking something like this 

![VM PROOF2](https://user-images.githubusercontent.com/78172218/150416960-c9230b3f-6e73-4579-b2d0-f5174720dce5.JPG)


