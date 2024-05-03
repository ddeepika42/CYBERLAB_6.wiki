# Vulnerability assessment using Metasploit

## Linux machine metasploitable2

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/b5de3a6c-95e5-40be-b4b0-b60885350e03)

## Scanning the machine with nmap

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/234d0311-fdcd-40ce-bdd9-3878355b6e09)

- We can see that there many services let's take any two and try to exploit it.

- First go with vsftpd 2.3.4 lets search in metasploit database using the search command

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/adafa67c-d0f7-4787-bc7f-e9efb6c5cc57)

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/17d796ba-05c3-4a8d-9cc7-54cb1da49898)

- After setting the host, running the command we were able to get root shell access into the metasploit system

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/d51841bd-fe7a-4989-aef4-92583235ccf4)

- Samba is running on port 139 and 445 so we will use a samba based exploit next

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/eb664f3e-f7be-450e-a7ad-0b63874a4b47)

- selected the exploit, now to adding the RHOST

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/08274327-95ea-4716-a844-61c8f91b4b33)

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/9f4a0ca2-b450-4173-9717-1f4c6b85c2a4)

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/c32ee2da-bf74-42f8-a125-7796ce2615c7)

- After the running exploit we get a root shell

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/8550f911-76c2-43cc-8d31-4a64be02d990)

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/73522f1e-1d5b-4fe9-82d0-db365533b852)

- Let's try get access to that machine using a reverse shell when get executed in the windows machine will give reverse connection to attacker machine.

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/5de1eb96-b035-4fa6-aa4f-c1ae0e0334fa)

- So we downloaded file target machine let's setup the listener We use exploit multi hander to interact with payload

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/29c14f7f-3c55-426b-a940-434ec1c5da66)

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/200ac5fb-3cff-4ed2-bafc-bc21c944ba5d)

- run the port and we'll get access to the victim windows

![image](https://github.com/ddeepika42/CYBERLAB_6/assets/59677495/ca3b51f1-d5e6-445b-ae96-80c0cee0bc59)


