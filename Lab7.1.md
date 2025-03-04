Command for accessing the MariaDB
* mysql -u <username> -p -h <hostname/IP>

MariaDB commands
* show databases;
* use <databaseName>;
* show tables;
* desc user;

SQL query
* SELECT <field_name> FROM <table_name>

hashcat command
* hashcat -m 12100 -a 0 <hashPasswordsFile> <wordlistFile>
* hashcat --show -m 12100 <hashPasswordsFile>