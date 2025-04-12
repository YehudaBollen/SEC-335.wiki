Metasploit
- Use nmap to find vulnerabilities that can be exploited
- use the "search" command in the msfconsole to search for exploits for the vulnerability
- the "options" command will shows the options that can be set on the exploit
- once the options have been set, typing "exploit" will run it
- once the exploit has been run, the command "shell" can be run and then other commands can be run against the server
- python -c 'import pty; pty.spawn("/bin/bash")' can be ran to create a more interavtice shell

Using frameworks to exploit can make things easier, as there are going to be more exploits to choose from, but crafting your own is a good habit and can result in finding new eploixts that have a better chance of working.