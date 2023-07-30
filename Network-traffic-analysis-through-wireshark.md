 # IP LAB EXPERIMENT – 2 [CYS 2023 - 2025]



1.**Understand PING and document it, then answer the following question: **

   **a.** Use ping  on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time 
          value from the results you got].   

               **IP address**: 			2404:6800:4002:82c::200e
               **Time to live value**:
               **Round-trip time value**:	Max:216ms/Min:131ms
   
![Screenshot (28)](https://github.com/aakashraajkumar/Internet-Protocol-task2/assets/73184652/0d1aa9fa-8646-4f2f-9a75-a78863187734)

   **b.** By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the 
          purpose of doing it. 

Generally the ping command sends 4 (Internet Control Message Protocol) echo request packets to the destination and waits for their corresponding replies.This is sufficient for basic network connectivity checking and latency measurement. In some scenarios sending more packet might be beneficial in,
Getting statistical accuracy.
Ensuring Network stability.
Packet Loss Detection.
Load Balancing and Testing.
Round trip time variability.

  


c.Ping your local host. Explain the purpose of doing it. 

	Pinging localhost helps in network troubleshooting.
