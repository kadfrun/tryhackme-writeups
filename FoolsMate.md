https://tryhackme.com/room/foolsmate

1. We open the IP_addr on a browser and on analysing, find that the website displays a popup when prompted for the checkmate move

2. The request is anaylsed in BurpSuite, and we find a POST parameter that uploads the moveset to the server

3. On sending it to the repeater and performing the intended checkmate, we bypass the popup and send it to the server. Thus we receive the flag

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/57732106-647f-43cc-95e6-6961687567b4" />

