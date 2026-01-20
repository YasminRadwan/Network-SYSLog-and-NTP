# Syslog & NTP Configuration – Cisco Packet Tracer

## Overview
This project demonstrates the implementation of Syslog and Network Time Protocol (NTP)
on Cisco devices to enable centralized logging and accurate time synchronization
across the network.

Syslog allows devices to send log messages to a central server for monitoring,
while NTP ensures all devices maintain consistent time for logs and scheduling.

---

## Tools & Technologies
- Cisco Packet Tracer
- Cisco IOS
- Syslog Server
- NTP Server
- TCP/IP

---

## Configuration Summary
The configuration includes:

- Configuring Syslog server IP on routers and switches
- Defining logging levels for device messages
- Configuring NTP client on network devices
- Setting NTP server for time synchronization
- Verification of Syslog messages and NTP synchronization

---

## Key Concepts Covered
- Centralized logging with Syslog
- Logging levels (Debug, Informational, Warnings, Errors, etc.)
- Network Time Protocol (NTP) configuration
- Time synchronization across devices
- Monitoring and troubleshooting network events

---

## Verification
Use the following commands to verify configurations:

- `show logging` – Verify Syslog messages and server reachability  
- `show ntp status` – Check NTP synchronization status  
- `show running-config` – Review full configuration  
- `ping <server_ip>` – Test connectivity to Syslog/NTP server

---

## Files Included
- `Syslog_NTP_Lab.pkt` – Packet Tracer file  
- `config.txt` – Full configuration exported from devices  
- `README.md` – This documentation

---

## How to Use
1. Open the `.pkt` file in Cisco Packet Tracer  
2. Review Syslog server and NTP server configuration on devices  
3. Check logging levels and ensure messages are being sent  
4. Verify time synchronization using:
show ntp status
show logging

5. Test connectivity to the servers with ping

---

## Author
**Yasmin Radwan**  
Networking & Security Trainee  
CCNA Certified
