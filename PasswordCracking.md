/etc/passwd contains usernames and other account information

/etc/shadow contains the hashed passwords and other hashing algorithim information. The format is Username:HashingAlgoID:Salt:HashedPassword
Unshadow uses the salt against the hashes to crack the password
[ShadowFileFormat](https://linuxize.com/post/etc-shadow-file/)


* JtR

john --wordlist=<wordlist> <unshadowFile>

* hashcat

hashcat -m <algo> -a 0 -o <outputfile> <unshadowFile> <wordlist>

Password cracking takes a while so give this time
