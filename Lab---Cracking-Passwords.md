## Summary
In this lab we used kali linux to get the hash files from protected zip files and ultimately crack the password on them. We used the terminal emulator to do this using 2 functions which are listed below. 

### zip2john [zipfile] > [textfile]
This takes the zip file and creates a text hash file out of it, which can then be used to run the next command on, which ultimately cracks the passoword.

### john [textfile]
This takes the created hash text file and tries to return to you a password it is cracking.