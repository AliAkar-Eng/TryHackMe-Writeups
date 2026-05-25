1)nmap -sS -p- target ip

2)nmap -p 8000 -sV ip we found that on port 8000 there was ICcast servivce vulnerable to remote code execution

3)used metaspploit with icecast built in exploitation and got a shell on target

4)scan target and saw what post exploitation model we can use

5)upgraded our shell to adminstarto

6)migrated to a process running lssas as nt authority system

7)loaded kiwi to help us exploit more

8)dumped credentials of user on this pc

and now we can do whatever we want 

DONE
