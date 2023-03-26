# Overview
The goal of this lab is to leverage "living off the land" and convince the target to connect to the attacker's box. 
# Useful Commands and Instructions
## Bash Reverse Shell
Here is the order/process for setting up the NC listener using Kali and Rocky:

![image](https://user-images.githubusercontent.com/71037439/227036130-cdd25cce-ac9a-4850-b8b4-eab2f8daf5bd.png)
 
Replace IPs/usernames as needed. 
 
Now let's apply this to another target: the "Pippin" machine we've already attacked is a good example. Since there's already a PHP backdoor uploaded via the anonymous user on FTP, we'll leverage that. Let's begin with the short bash script that was just used--to avoid complications with formatting, I was given a recommendation by my professor to try encoding the URL instead of using "+" and the escape character "\". 

Using CyberChef to encode the URL: 

![image](https://user-images.githubusercontent.com/71037439/227796677-2829ce2e-8542-4e14-b20e-0adc06cb93c1.png)
 
Using the reverse shell (starting a NetCat session and using the simple PHP backdoor leveraged with encoded URL to execute short script that points back to the listener):

![image](https://user-images.githubusercontent.com/71037439/227796845-a8c1444c-1f95-4be4-8959-42da4650abbd.png)
 
Above you can see that it was possible to run commands against the machine such as `whoami`.
## Windows PowerShell Reverse Shell

Disable Antivirus (until next reboot) via PowerShell:
```PowerShell
Set-MpPreference -DisableRealtimeMonitoring $true
```
# Issues and Troubleshooting
One of the major issues I faced while working on this lab was the setup/implementation of the script on Pippin. It took lots of trial and error, and eventually a short conversation with the professor to clarify a stable process. I'd found an appropriate way of executing the reverse shell, however, I needed to ensure that the URL was reading properly. I achieved this with the URL encoding that was recommended to me.
# Questions/Reflection
