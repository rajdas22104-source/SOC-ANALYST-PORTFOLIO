# Network Traffic Analysis: Info-Stealer Malware (`tcpdump`)

**Q1. How many total packets are in the packet capture?**
* **Answer:** `152`
* **Command:** `tcpdump -r practice_infostealer.pcap | wc -l`

![Q1 Total Packets](SCREENshot/png1.png)

---

**Q2. How many ICMP packets are in the packet capture?**
* **Answer:** `8`
* **Command:** `tcpdump -r practice_infostealer.pcap icmp | wc -l`

![Q2 ICMP Packets](SCREENshot/png2.png)

---

**Q3. What is the ASN of the destination IP address that the endpoint was pinging?**
* **Answer:** `AS15169` (Google LLC — destination IP `8.8.8.8`)
* **Command:** `tcpdump -r practice_infostealer.pcap -nn icmp`

![Q3 Destination IP ASN](SCREENshot/png3.png)

---

**Q4. How many HTTP POST requests were made in the packet capture?**
* **Answer:** `3` (Note: `grep -c 'POST'` shows 6 due to packet headers/payload output, actual POST requests are 3)
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A | grep -c 'POST'`

![Q4 HTTP POST Requests](SCREENshot/png4.png)

---

**Q5. Look for any credentials within the payloads of any HTTP packets, what is the password you uncover?**
* **Answer:** `Summer2024!Fin`
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 80" | grep -i 'Password'`

![Q5 HTTP Credentials](SCREENshot/png5.png)

---

**Q6. Aside from HTTP on port 80, what is the other most frequent well-known destination port number?**
* **Answer:** `21` (FTP — 40 packets)
* **Command:** `tcpdump -r practice_infostealer.pcap -nn | awk '{print $5}' | awk -F. '{print $NF}' | sort | uniq -c | sort -nr`

![Q6 Destination Port Frequency](SCREENshot/png6.png)

---

**Q7. What set of valid credentials did the endpoint use to access the file sharing server?**
* **Answer:** `svc_backup:B@ckup#Ast2024`
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 21" | grep -E "USER|PASS"`

![Q7 FTP Credentials](SCREENshot/png7.png)

---

**Q8. What is the name of the file that was retrieved from the file sharing server?**
* **Answer:** `Q4_payroll_export.xlsx`
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 21" | grep -iE "retr"`

![Q8 Retrieved File](SCREENshot/png8.png)

---

**Q9. Based on the unique User-Agent string found within the HTTP requests, what is the name of the related malware?**
* **Answer:** `Vidar` (from `Vidar/2.0`)
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 80" | grep -iE "user-agent|Get|Host"`

![Q9 Malware User-Agent](SCREENshot/png9.png)

---

**Q10. In defanged format, what was the full URL that the endpoint tried to connect to using the user agent identified above?**
* **Answer:** `hxxp://update-check[.]example-c2[.]net/panel/config[.]bin` (and `/gate/collect[.]php`)
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 80" | grep -iE "user-agent|Get|Host"`

![Q10 Defanged C2 URL](SCREENshot/png9.png)

---

**Q11 [Bonus]. What is the full title of the YouTube video that the user requested?**
* **Answer:** `Blue Team Basics: Hunting Beacons in Packet Captures - YouTube`
* **Command:** `tcpdump -r practice_infostealer.pcap -nn -A "tcp port 80" | grep -i "<title>"`

![Q11 YouTube Video Title](SCREENshot/png10.png)