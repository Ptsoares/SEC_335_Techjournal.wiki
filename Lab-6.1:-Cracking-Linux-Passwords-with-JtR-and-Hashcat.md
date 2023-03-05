# Overview
The goal of this lab is to leverage the accounts discovered in the previous lab (Password Guessing) and crack additional passwords.
# Useful Commands and Instructions
The `id` command can help identify what groups a user is in (this is how to identify a root user). 
 
When examining the `/etc/passwd` file, there are indicators of what hashing algorithm is being used. Below is a screenshot showing the translation:
![image](https://user-images.githubusercontent.com/71037439/222928435-87422af1-8038-4a54-964a-e51b7d566fb2.png)
 
[Source](https://www.cyberciti.biz/faq/understanding-etcshadow-file/#:~:text=The%20%2Fetc%2Fshadow%20is%20a,only%20to%20the%20root%20user.) 
 
The resource above also shows the positioning of the hash algorithm relative to other information. The order of elements (between colons) is:
1. Username
2. Hashed password ("Usually password format is set to `$id$salt$hashed`", make sure to see the image above for what the `$id` means for each hashing algorithm)
3. Last password change (lastchanged)
4. Minimum (number of days between password changes)
5. Maximum (number of days the password is valid)
6. Warn (how many days before password expiration that user is warned to change password)
7. Inactive (Number of days after password expires that account is disabled)
8. Expire (Date of expiration of the account) 
 
Once you've copied the contents of /etc/passwd and /etc/shadow to your own system, you can utilize unshadow and john the ripper. Below is the command that I used to do so, and there's also a link to the unshadow documentation:
```
unshadow /home/champuser/week6/etc_passwd.txt /home/champuser/week6/etc_shadow.txt > /home/champuser/week6/parker.crack.password.db
```
[Documentation](https://www.kali.org/tools/john/#unshadow) 
 
Now that we have the unshadow file, it can be used alongside a wordlist to crack the passwords. In the interest of testing/saving time, I pulled just one of the three users that was generated after this series of events. This new file was named "galadriel.crack.password.txt". 
 
I then ran this file using JtR:
```
john --wordlist /home/champuser/rockyou.txt /home/champuser/week6/galadriel.crack.password.txt
```
Note that in order to get the wordlist I first had to extract the file and then point JtR to the extracted file.
# Issues and Troubleshooting

# Questions/Reflection
