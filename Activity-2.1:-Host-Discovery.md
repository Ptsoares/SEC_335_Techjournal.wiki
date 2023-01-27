# Overview
The goal of this lab was to start utilizing active reconnaissance techniques including scanning for hosts on our Kali box.
# Useful commands and instructions
The command below is how I output the contents of the bash file [IPscan.sh](https://github.com/Ptsoares/SEC_335_Techjournal/blob/main/IPscan.sh) to the "sweep.txt" file
```
bash [FILENAME].sh > [FILEPATH/FILENAME]
```

# Issues and troubleshooting
I initially didn't know how to run the bash script that I'd created, so I looked up the proper syntax. Simply running `bash [FILENAME].sh` was the solution.
 
When using the bash scripts that were in the textbook to attempt pinging the hosts of the private IP range, I accidentally pointed to the script itself as opposed to the file containing the IPs. Once I did point it to the file with the IPs, I realized I needed to adjust the format because my file was set up as a .csv and not separated by different lines for each IP. This allowed the script to work as expected. 
 
In order to meet the parameters of the deliverable, I needed to point this output to another file. I was refreshed on how the `>` symbol works to send the default output of a script to a file path. I also learned that `:` can be used to specify "NULL" in a bash file, since I wanted to adjust the script without deleting too many things. I used the `>` after my bash command to send the output of the script to a file called "sweep.txt". Since I was undergoing multiple test attempts, I kept using `>` as opposed to `>>` because I wanted to overwrite the contents until I got results I found satisfactory.
# Additional questions, etc.
Here's a [reference](https://learning.oreilly.com/library/view/kali-linux-penetration/9781119719083/c02.xhtml#head-2-16) to where I got the IPscan script base, which was made by Gus Khawaja