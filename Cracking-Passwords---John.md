### Cracking Passwords

In this lab we used a tool in Kali called John the Ripper to crack a password on a zip file. It was the first time I've actually used a tool in Kali so it was really cool. It was a good demonstration of the vulnerability of weak passwords. After John identified the hash it only took about 2 seconds for it to crack the password. The lab was short and simple, but I thought it was awesome. I really want to learn more about the tools that kali has to offer. This summer I plan on doing a lot of my own stuff. 

### Using John the Ripper

In this instance, we were working with a zip file that was password protected. To find the hash for the file we used the command:

* ```zip2john``` EX: ```zip2john protected.zip > hashfile.txt``` This finds the hash of protected.zip and saves it to a file called hashfile.txt

Now that we have the hash of the file we can use it to crack the password for protected.zip. To do this we use the command:

* ```john``` EX: ```john hashfile.txt```

