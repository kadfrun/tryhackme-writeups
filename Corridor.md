https://tryhackme.com/room/corridor

1. Inspecting the IP_addr using nmap, we find only port 80 is open.
`nmap -Pn -sV ip_addr`

2. We run a dirsearch for the host, and find no directories.

3. Opening in browser, and inspecting the website, we find each room in the picture leads to a webpage (this is confirmed by a curl command)
`curl -i ip_addr`

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/50a267e8-19bb-40d0-8ce0-f551ef769eac" />

5. As each room clearly had a hash in the URL, using the website `crackstation.net`, we find that the rooms were numbered 1-13 in MD5 Hash Format.

6. From logic, we try inputing 0 and 15 in MD5 Hash format in the URL, and find the flag with 0.
