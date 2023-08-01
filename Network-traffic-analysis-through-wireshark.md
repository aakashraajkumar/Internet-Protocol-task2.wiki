 # IP LAB EXPERIMENT – 2 [CYS 2023 - 2025]



1.**Understand PING and document it, then answer the following question.**

   **a.** Use ping  on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time 
          value from the results you got].   

               IP address:	      142.250.205.142
               Time to live value:    110
               Round-trip time value: Max:878ms/Min:78ms
   
![Screenshot 2023-08-01 074102](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/20f25e8a-0d7c-4b62-a2fc-53e3749bcdad)

   **b.** By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the 
          purpose of doing it. 

                Generally the ping command sends 4 (Internet Control Message Protocol) echo request packets to the destination and waits for their 
          corresponding replies.This is sufficient for basic network connectivity checking and latency measurement. In some scenarios sending more packet 
          might be beneficial in,
                  1.Getting statistical accuracy.
                  2.Ensuring Network stability.
                  3.Packet Loss Detection.
                  4.Load Balancing and Testing.
                  5.Round trip time variability.

  ![Screenshot (31)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/aaf66373-48f7-4eab-be8e-3cea2915cee1)

   **c.** Ping your local host. Explain the purpose of doing it. 

	Pinging localhost helps in network troubleshooting. The local address is a loopback address which allows the host to communicatee with itself. 
     This is beneficial in,
                 1.verifying host's network stack of operating system.
                 2.checks ICMP traffic within the system. Failure indicates the problem in local firewall or configurations.
                 3.Verifying TCP/IP configurations.
                 4.For a quick check of network applications or service.
               
  ![Screenshot (30)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/9c4c5615-cb98-4406-90c1-864ea1051cff)

**2.** **Read the Unix manual page for traceroute OR help for tracert. Describe the three things that you found most useful in the result.**
   
       **Tracert** is a network diagnostic tool in windows.
       1.It shows the path that packet takes from the localhost to remote destination host along with their names and Ip address.
       2.By analyzing the ip address of the intermediate we can approximate the geolocation of the hops.
       3.It provides the no.of.hops and Round trip time of each hop. This helps us to detect latency issues.
  **a.**  
  ![Screenshot (32)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/946226d1-b4c6-48da-9f19-c0fce25cf80f)

  **b.**
  ![Screenshot (34)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/9485c9f4-9806-4f8b-a4bd-b887310e2264)

      1.My machine was 14 hops away from google.com.
      2.In the below image the TTL and ip addresses are different. That is because of the change in route, which packets may take. This difference based 
        on network topology,traffic in that route or due to the hops that drop packets so often and so on.

  ![Screenshot (35)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/951fb823-c639-4f5e-a04e-096ed1860907)

**3. You have to read about NETSTAT from the manual page or help, before answering the below  questions:**
       
**a.**Use netstat to display information about the routing table.
   
  ![Screenshot (36)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/924def4a-695a-4a88-a7e5-f5e77f5ed3cd)

  ![Screenshot (37)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/5a83c424-bfbd-40ee-9831-6fea7a02f8c4)

**b.** Use netstat to display about ethernet statistics.
   
  ![Screenshot (38)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/de59a7b1-9858-4a98-b355-12d7ef09e655)

**4. What is the purpose of NSLOOKUP? Answer the following questions below:**

**a.** Use nslookup to find out the internet address of the domain amrita.edu.

  ![Screenshot (39)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/b81678d4-7268-4173-a3d5-11fe1f6c6594)

**b.** What is the mail exchanger for the domain google.com.
  
  ![Screenshot (40)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/f2955ef8-4188-4d34-b337-c60702fc9080)

**c.** What is the name server for amrita.edu
  
  ![Screenshot (41)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/90bae335-f0e9-4092-81c2-71a94b44084a)

**5. What is ARP and RARP?**
        
         ARP(Address Resolution Protocol) and RARP(Reverse address resolution protocol) are two different protocols to map two different addresses in 
     network. ARP is used to resolve IP addresses to MAC addresses and RARP is complete opposite. It is used to resolve IP addresses from MAC addresses.

**a.** Use arp command to find the gateway address and host systems hardware address.

  ![Screenshot (42)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/37d82c32-c2b4-4e48-8633-b8422d219bc6)

**b.** How do you find the arp entries for a particular interface?

  ![Screenshot (43)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/cafd4947-19a1-45fa-8e0c-2a1508fbb099)

**c.** How do delete an arp entry?

![Screenshot (44)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/21c5cab2-e0d8-45ac-a157-049d190490ab)

**d.** How do you add and arp entry in arpcache?

  By using the command **arp -s ip-address MAC-address**
  
**7(1).You, as a SOC analyst noted that someone tried to send information (PING) to unknown IP address, and you are suspecting some malicious information might transferred in it. Analyze the traffic file.**

**a.** Find the data transferred.
        
           Data: 7061737321402324
![Screenshot (45)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/7adc0f67-798e-4e71-a096-bbd78927a3b7)

**b.** Find the source and destination IP of that log.

            Source:192.168.31.89         Destination:192.168.31.16
            Source:192.168.31.16         Destination:192.168.31.89

![Screenshot (45)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/e79264b2-5d8a-47eb-b0a6-85408fc7ec44)

**c.** Find the Data length (Bytes) and verify the checksum status on destination.

            Data length: 8 bytes.
        checksum status: Good.

![Screenshot (47)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/a11476a3-e9d1-4520-82c8-31f03530e769)


**7(2). Now you have found that some kind of file has been downloaded by insider in unencrypted web traffic. Your task is to**

**a.** Find the name and type of file.

![Screenshot (50)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/dca3e126-e203-4ed5-92e0-4b810b32c818)

**b.**Export that file from that web traffic, then analyze the file for any secret information.

![Screenshot (49)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/b1463762-dc45-4807-a0f9-dba7f09a231a)

**c.** Find the hostname in which the file is stored. 

        Host Name:192.168.31.67

![Screenshot (49)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/b1463762-dc45-4807-a0f9-dba7f09a231a)

**7(3). Based upon their activities, auditing team has started investigation against them and found that the insider passed some sensitive information via call to someone. The traffic has been captured.**

**a.**  Analyze the traffic and find those conversations and extract the sensitive information in 
it. 

Hi..Hello customer support team, this is sashi here.I would like the password to clear this level.could you help in that.Okay and Don't share the password to anyone.Sure.L as in lastofus I as in Igenic M as in mass effect B as in battlefield O as in outlast.Thank you.Thank you.

![Screenshot (52)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/c543f85f-add2-4cb0-9ebd-cf755eeed1a0)


**b.** Find the call-ID when the status of the call is ringing.

![Screenshot (51)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/20002ded-9b63-4c3b-8fd8-9a8c6309331a)

**4. On further investigation, you have a suspect on some wireless device communications. List out the Bluetooth devices communications from this traffic and find the details about native Bluetooth adapter.**\

![Screenshot (53)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/86e0dc3f-a032-4899-8553-3030399e1d6d)


**b.**b. Geo locate all the endpoint of wireless devices. 

![Screenshot (54)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/12479582-df82-4058-a166-f7348fd188b9)

![image](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/df7bbb72-1627-4f20-b3a8-9cf9732426c3)


**c.**  Analyze the protocol level information transfer between wireless devices.

![Screenshot (56)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/5863cd93-2e45-42fb-a2b3-0f3c77d1e307)



