# Overview
The goal of this lab is to learn more about utilizing the skill of password guessing and the associated process of analyzing existing public facing content.
# Useful Commands and Instructions
We're going to start by utilizing `nslookup` similarly to what was applied in Activity 3.1:
```
nslookup [IP_ADDRESS] [DNS_SERVER_ADDRESS]
``` 
For example: 

![image](https://user-images.githubusercontent.com/71037439/218600760-66df6009-03e9-4069-b5ea-3024deb6c54b.png)
 
The target webpage has user bios, which means that we have potential usernames, and personal descriptions may provide some words to enter into a wordlist. 
 
## Notes on using CeWL 
The command below utilized the built-in Kali tool "CeWL" which uses a spider that can be used to generate word lists. The options utilized in the command below are as follows:
1. `-d` is for the **depth**. This specifies how many directories deep to search (since we're specifying the page we want we set this to just 1, default = 2 
2. `-m` is used to set the **minimum word length** (default = 3, I specified for clarity/intent)
3. `-w [FILENAME]` is used to **direct output to a file** as opposed to the standard output (typically printed to console)
4. wrap up the command by specifying the **site URL** 
 
Here's the man page for reference:
https://manpages.org/cewl

```
cewl -d 1 -m 3 -w cewlwordlist[CONTEXT].txt [SITE_URL]
``` 
![image](https://user-images.githubusercontent.com/71037439/218606326-b26fabd7-8265-4d40-897a-015fa680faf8.png)
 
From this point, I edited the wordlists to remove all unlikely words (ex. "and","the", etc.)--this was the simplified list. Then I trimmed some more based on the content of the user's bio--this was the small list. 
 
The next step in this process was to mangle the small wordlists. By using `rsmangler`, we're able to take the words from the word list and make them possible passwords:
```
rsmangler --file [SOURCE_WORDLIST] -x 12 -m 9 -l -s -e -i -p -u -a --output [OUTPUT_FILE_NAME].mangled.txt
``` 
(Note that the ".mangled" file extension isn't necessary, it just helps as a naming convention. All of the switches mentioned as followed (besides --file and --output) are specified to FILTER OUT those results. `--file` specifies the source file to input, `-x` specifies max word length, `-m` specifies minimum word length, `-l` specifies "lowercasing" the word, `-s` swaps the case of the word, `-e` adds "ed" to the end of the word, `-i` adds "ing" to the end of the word, `-p` permutates all of the words, `-u` uppercases the word, and `-a` creates an acronym based on the words in the list. 
 
[Rsmangler documentation](https://www.kali.org/tools/rsmangler/#tool-documentation)
## Notes on using rsmanglier with parameters

## make note of any issues and how they were resolved

## Notes on medusa, hydra, or ncrack

# Issues and Troubleshooting

# Questions/Reflections
