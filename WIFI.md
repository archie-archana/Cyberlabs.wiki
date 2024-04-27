# 1. Learn the basic working of Wi-Fi and its types with various types of attacks on it.
Wi-Fi, short for Wireless Fidelity, is a technology that enables electronic devices to connect to a wireless local area network (WLAN), typically using the 2.4 GHz or 5 GHz frequency bands.

Basic Working of Wi-Fi:
Radio Signals: Wi-Fi works by transmitting data over radio waves. Devices such as computers, smartphones, and routers communicate by sending and receiving these radio signals.

Access Points (APs): Wireless routers or access points act as the central hub for Wi-Fi connections. They receive data from connected devices and transmit it to other devices on the network and vice versa.

Network Identification: Wi-Fi networks are identified by their Service Set Identifier (SSID), which is essentially the network name. Devices scan for nearby SSIDs and connect to the desired network.

Authentication and Encryption: Once a device connects to a Wi-Fi network, it typically undergoes an authentication process to verify its identity. Encryption protocols such as WPA2 or WPA3 are used to secure data transmission over the network.

Types of Wi-Fi:
802.11b/g/n: These are older Wi-Fi standards operating primarily in the 2.4 GHz frequency band. They offer relatively slower speeds compared to newer standards.

802.11ac: Also known as Wi-Fi 5, this standard operates in both the 2.4 GHz and 5 GHz bands, providing faster speeds and improved performance compared to older standards.

802.11ax: Also referred to as Wi-Fi 6, this is the latest Wi-Fi standard offering even higher speeds, lower latency, and improved efficiency, especially in high-density environments.

Types of Wi-Fi Attacks:
Eavesdropping (Passive Attacks): Attackers can intercept Wi-Fi signals to capture sensitive information such as passwords or financial data without actively engaging with the network.

Man-in-the-Middle (MITM) Attacks: In this type of attack, the attacker intercepts communication between two parties, potentially altering or eavesdropping on the data being transmitted.

Brute Force Attacks: Attackers attempt to crack Wi-Fi passwords by systematically trying all possible combinations until they find the correct one.

Evil Twin Attacks: Attackers set up rogue access points with the same SSID as a legitimate network, tricking users into connecting to it and potentially exposing their data.

Denial of Service (DoS) Attacks: Attackers flood a Wi-Fi network with an overwhelming amount of traffic, causing it to become unavailable to legitimate users.

WPS Vulnerabilities: Wi-Fi Protected Setup (WPS) is a feature that simplifies the process of connecting devices to a Wi-Fi network, but it can also introduce security vulnerabilities if not properly configured, allowing attackers to gain unauthorized access.

These are just a few examples of the types of attacks that can target Wi-Fi networks. Implementing strong encryption, regularly updating firmware, and using strong, unique passwords are essential practices to mitigate these threats.

Connect Wireless Adapter
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/9d4ca397-b12a-4ed3-a6c5-4ed1a609479f)

We have to start monitor mode in wireless adapter
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/5762d4dd-debf-49c2-bdc6-afaa9edb132a)

# 2. Perform Wi-Fi fingerprinting using Wigile, Inssider, and Kismet.
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/61470458-aa7d-4f5b-994d-3a74e5d12c5c)

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/b2fdd25c-daca-4c94-8ee2-b06149bad534)


3. Create an Access point with any Wi-Fi encryption standard and start testing the security of that connection using any Wi-Fi security testing tools, which should include (Aircrack-Ng, Wifite, not limited). Try to capture the 4-way handshake using these methods.



It starts bruteforcing the password with wordlist
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/4265bc38-b2e6-4114-976e-2e6c1e234c7a)

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/4c9bbf9f-2217-4a6e-9749-1b0a85e63d3f)
So it 1 deauthenticate the clients in that is connected to target network try to capture the handshake.
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/f527a170-3eac-4455-b057-ae4e25573a52)
It saves it as a pcap file and try to crack the password using the specified wordlist and we can see the key after cracking the i.e 12345678.

So we try analyze the wireshark pcap that is saved along with this we can see that the 4 hand shake was captured.

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/984d8102-06d0-472a-8787-c814fd2ea54d)

Also you have to create your dictionary file for cracking the passwords.
To generate a wordlist, we can use the crunch command.

crunch 8 12 012345678abcdefghijklmnopqrstuvwxyz -o wordlist.txt
![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/5c3f323e-f875-47a6-b2fe-6299870c8d63)

Use Rouge AP (WifiPhisher) to create an Evil twin, perform a basic phishing attack using this rouge AP, and document the difference between the two attacks you have performed.
We have install WifiPhisher. sudo apt install WifiPhisher

When run WifiPhisher we have to select which wifi fake have to create.


![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/525646e1-9d24-401d-a162-bbcee8f66415)

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/625a9585-d48e-4746-a475-01874d42dbbc)

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/5b57f5c4-47dd-451d-a886-76b80ee96a4e)

![image](https://github.com/archie-archana/Cyberlabs/assets/140914702/02936c59-00be-48fe-b918-a88fb4176ab5)




