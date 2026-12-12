https://tryhackme.com/room/cyberheroes

1. Simple nmap scan of the IP address, we find port 22 (SSH) and 80 (HTTP) open
`nmap -Pn -sV 10.48.185.61`

2. We run a dirsearch to find all the directories of the IP address
`dirsearch -u 10.48.185.61`

3. We find a login page as '/login.html'. Hence we run a hydra command:
`hydra -L /loginDatabase/ADDRESS -P /passwordDatabase/ADDRESS 10.48.185.61 http-get`
The result is that every combination of login and password gets accepted. This is happening because the website is handling the login page through a JavaScript popup.

4. Hence we use curl to display raw HTTP response as:
`curl -i http://10.48.185.61/login.html`

5. Analysing the output we find username and password (password is coded in reverse). Hence we get the flag

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/da3905c8-8810-4de3-8c0d-746f3e8f6d39" />
