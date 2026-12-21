# SOC Home Lab

Project Overview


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

## Phase 1 Complete
