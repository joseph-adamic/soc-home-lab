# SOC Home Lab

Project Overview

- Phase 1 Lab Setup
- Phase 2 Network reconnaissance
- Phase 3 Traffic analysis
- Phase 4 Network analysis and threat detection software
- Phase 5 Define detection rules
- Phase 6 Alert investigation
- Phase 7 incident report

## Phase 1: Lab Setup
Create isolated network between two machines, Kali Linux and Ubuntu

## Network Configuration

| OS | Host Address | Subnet Mask |
| :--- | :---: | ---: |
| Kali | 192.168.100.10 | 255.255.255.0 |
| Ubuntu | 192.168.100.20 | 255.255.255.0 |


### Kali
```
sudo ip addr add 192.168.100.10/24 dev eth1
sudo ip link set eth1 up
```

### Ubuntu
```
sudo ip addr add 192.168.100.20/24 dev enp0s8
sudo ip link set enp0s8 up
```
## Connectivity Testing

### Kali to Ubuntu
```
ping 192.168.100.20
```
### Ubuntu to Kali
```
ping 192.168.100.10
```
## Result
Both machines successfully exchanged pings

### Checklist
- [x] Phase 1 Lab Setup
- [ ] Phase 2 Network reconnaissance
- [ ] Phase 3 Traffic analysis
- [ ] Phase 4 Network analysis and threat detection software
- [ ] Phase 5 Define detection rules
- [ ] Phase 6 Alert investigation
- [ ] Phase 7 incident report


## Phase 2: Network Reconnaissance

Our Ubuntu machine currently has no exposed services, lets simulate a server that an attacker could find

### Ubuntu
```
sudo apt update
sudo apt install openssh-server
```
```
sudo systemctl enable --now ssh
```

## Troubleshooting: SSH Service Failed to Start
I ran into an issue starting ssh \
I received this error message when enabling the service

<img width="884" height="146" alt="image" src="https://github.com/user-attachments/assets/57c3c559-be6a-4326-b180-05421b49d990" />

I reviewed the logs collected by the systemd journal
```
sudo journalctl -xeu ssh.service --no-pager
```
The logs showed that there were no host keys available for ssh to use
<img width="878" height="43" alt="image" src="https://github.com/user-attachments/assets/1cd21c61-5321-463e-9d4f-7e42b8db4481" />

I generated new host keys
```
sudo ssh-keygen -A
```
Reset the failed state and restarted ssh
```
sudo systemctl reset-failed ssh
sudo systemctl restart ssh
```
SSH service up and running
<img width="727" height="281" alt="image" src="https://github.com/user-attachments/assets/ee237404-efd8-45a7-8e5b-420b574ad2a0" />

## nmap scan
### kali
```
nmap -sV 192.168.100.20
```

## Result
Attacking machine identified an SSH service listening on TCP port 22 on target machine  

<img width="767" height="208" alt="image" src="https://github.com/user-attachments/assets/4367293a-1f65-469a-a81a-7d64654b2b7d" />

### Checklist
- [x] Phase 1 Lab Setup
- [x] Phase 2 Network reconnaissance
- [ ] Phase 3 Traffic analysis
- [ ] Phase 4 Network analysis and threat detection software
- [ ] Phase 5 Define detection rules
- [ ] Phase 6 Alert investigation
- [ ] Phase 7 incident report

## Phase 3: Traffic Analysis

We will use Wireshark to monitor traffic and identify suspicious connections

### Ubuntu
Install wireshark
```
sudo apt install wireshark
```
Select yes to allow all users to capture packets
<img width="620" height="347" alt="image" src="https://github.com/user-attachments/assets/0a79b3cd-0c7c-4fda-9d5b-0984d1a81736" />

Add user to add user to wireshark group
```
sudo adduser $USER wireshark
```

## Baseline ICMP Traffic Analysis

Ping Ubuntu machine
```
ping 192.168.100.20
```

ICMP packets captured on Ubuntu
<img width="1271" height="437" alt="image" src="https://github.com/user-attachments/assets/84782bed-0c93-4c9f-9463-30392b42bedb" />


