sudo chmod u+s <filename> - Can be used to add the suid bit to a file

find <directory> -perm /4000 - can be used to search for suid programs

find <directory> -type <file or directory> -perm -o+w - can be used to find world writable files