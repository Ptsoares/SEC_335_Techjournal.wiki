# Overview

# Useful Commands and Instruction
## Lab Prep
In order to conduct this lab properly, a series of commands must be run to initialize the environment (Note this lab is in Kali):
```
sudo systemctl enable mysqld 
sudo systemctl start mysqld
sudo mysql_secure_installation
```
When prompted, use the following answers:
```
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
Remove anonymous users? 
Disallow root login remotely? [Y/n] y[Y/n] y
Remove test database and access to it? [Y/n] y
Reload privilege tables now? [Y/n] y
```
Pull this repo in whichever directory you'd like to work in, and `cd` into the proper subdirectory:
```
git clone https://github.com/skyblueee/sqli-labs-php7.git
cd sqli-labs-php7
```
Add your password you set into the `sql-connections/db-creds.inc` (blank field in quotes). Start the application after with:
```
php -S 127.0.0.1:8090 -t .
```
Navigate to and open index.php (`sqli-labs-php7/Less-1/index.php`). 

Edit the index.php file (note the highlighted section commented with "//SEC335":

![image](https://user-images.githubusercontent.com/71037439/228083689-2ef82077-8c2e-4663-a881-23bf73f1139d.png)

![image](https://user-images.githubusercontent.com/71037439/228084544-18c27ea2-6f2b-4a3b-8888-aa40f6545ed0.png)

These additions are responsible for updating error handling and debugging capabilities since by default you wouldn't get the same amount of information.
# Issues and Troubleshooting

# Questions/Reflection
