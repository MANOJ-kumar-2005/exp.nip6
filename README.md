# Ex. No: 6 Identifying MAC and IP Addresses Using Packet Tracer
# Date: 
________________________________________
# Objective
To use Cisco Packet Tracer simulation mode to capture and analyze MAC and IP address information for both local and remote network communication.
________________________________________
# Apparatus/Tools Required
•	Cisco Packet Tracer<br>
•	Pre-configured network topology (as provided in the activity file)<br>
•	PCs, switches, router, hub, and wireless access point (as per given setup)<br>
________________________________________
# Network Topology Diagram
# Description:
•	The topology contains a local network (172.16.31.0/24) connected to a remote network (10.10.10.0/24) via a router.<br>
•	Devices include PCs, switches, hub, and wireless AP.<br>
(Insert screenshot of your Packet Tracer setup here)<br>
________________________________________
# IP Addressing Table
(Example – actual values from simulation)<br>
Device	IPv4 Address	Subnet Mask	MAC Address<br>
PC-A	172.16.31.5	255.255.255.0	00D0:D311:C788<br>
PC-B	172.16.31.2	255.255.255.0	000C:85CC:1DA7<br>
Router (G0/0)	172.16.31.1	255.255.255.0	00D0:BA8E:741A<br>
PC-Remote	10.10.10.2	255.255.255.0	00D0:588C:2401<br>
________________________________________
# Procedure
# Part 1: Local Network Communication
1.	Click PC-A (172.16.31.5) and open the Command Prompt.<br>
2.	Enter ping 172.16.31.2.<br>
3.	Switch to Simulation Mode and repeat the ping.<br>
4.	When the PDU appears, click it and record: Destination MAC, Source MAC, Source IP, Destination IP, and the device name.<br>
5.	Use Capture/Forward to follow the PDU through the network until it reaches PC-B.<br>
6.	Record the information in a table.<br>
7.	Repeat the above process for:<br>
o	Ping from 172.16.31.3 to 172.16.31.2<br>
o	Ping from 172.16.31.5 to 172.16.31.4<br>
Part 2: Remote Network Communication<br>
1.	From PC-A (172.16.31.5), enter ping 10.10.10.2.<br>
2.	Switch to Simulation Mode and repeat the ping.<br>
3.	When the PDU appears, note the Destination MAC, Source MAC, Source IP, and Destination IP.<br>
4.	Follow the PDU step-by-step until it reaches the remote PC.<br>
5.	Observe how MAC addresses change at the router while IP addresses remain constant end-to-end.<br>
________________________________________
# Example Data Recording Table
At Device	Dest. MAC	Src MAC	Src IPv4	Dest IPv4<br>
172.16.31.5	000C:85CC:1DA7	00D0:D311:C788	172.16.31.5	172.16.31.2<br>
Switch1	000C:85CC:1DA7	00D0:D311:C788	N/A	N/A<br>
172.16.31.2	00D0:D311:C788	000C:85CC:1DA7	172.16.31.2	172.16.31.5<br>
________________________________________
# Output (Screenshots)
•	PDU details for local communication<br>

STEP - 1

<img width="1917" height="1137" alt="Screenshot 2026-08-05 105901" src="https://github.com/user-attachments/assets/401a572d-057b-47ec-922a-eabedd42ee06" />
<img width="1917" height="1138" alt="Screenshot 2026-08-05 105818" src="https://github.com/user-attachments/assets/d1166ca6-e597-4f37-bae8-29a0a4336ecb" />

STEP - 2

<img width="1917" height="1136" alt="Screenshot 2026-08-05 110234" src="https://github.com/user-attachments/assets/3cc27952-e81b-4022-b0e5-1bcb45205c26" />
<img width="1917" height="1137" alt="Screenshot 2026-08-05 110539" src="https://github.com/user-attachments/assets/4d4aa9ef-0e09-475c-98a6-c830ad1280ad" />

<img width="1917" height="1138" alt="Screenshot 2026-08-05 110652" src="https://github.com/user-attachments/assets/6bb4fea2-bbb4-42e3-8d0a-04df4ebfd4f4" />
<img width="1917" height="1142" alt="Screenshot 2026-08-05 110741" src="https://github.com/user-attachments/assets/0b5ca14f-0463-4512-942d-34d98d06e7e6" />

•	PDU details for remote communication<br>

<img width="1917" height="1140" alt="Screenshot 2026-08-05 111043" src="https://github.com/user-attachments/assets/84e941e0-85d6-4f40-bd50-e000249e2410" />
<img width="1917" height="1138" alt="Screenshot 2026-08-05 111110" src="https://github.com/user-attachments/assets/68a7cb6d-7366-4bb6-a50b-88f221d06e9a" />

•	Tables showing MAC/IP changes through each device<br>

<img width="1917" height="1140" alt="Screenshot 2026-08-05 111248" src="https://github.com/user-attachments/assets/fed98411-f488-49f8-87ee-5516374c071c" />

________________________________________
# Result
Successfully captured and analyzed MAC and IP addresses for both local and remote communications. Verified that MAC addresses change at each hop while IP addresses remain constant from source to destination.

