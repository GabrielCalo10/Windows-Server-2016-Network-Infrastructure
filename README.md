# Windows Server 2016 VMware Network Infrastructure Project

## Project Overview

This project documents a Windows Server 2016 network infrastructure lab completed using VMware.

The lab includes four virtual machines:

- DC1 - Domain Controller, DNS, DHCP, WINS, and RAS/VPN server
- DM1 - Router
- CL1 - Client machine
- CL2 - Client machine with DHCP reservation

## Network Design

The lab uses the following network ranges:

- 192.168.100.0/24
- 192.168.200.0/24

## Domain Information

- Active Directory domain: gcalo.local

## Services Configured

- Active Directory Domain Services
- DNS
- Reverse Lookup Zone
- DHCP
- DHCP Reservation
- WINS
- Routing
- Remote Access Service
- VPN client connection

## VMware Environment

This project was completed using VMware virtual machines.

The actual VMware VM files are not included in this repository because they are too large and may contain sensitive information.

## Repository Contents

- `/documentation` - project report and written documentation
- `/screenshots` - proof of configuration and testing
- `/configs` - sanitized configuration notes
- `/accounts` - sample user account structure without passwords

## Security Notice

This repository does not include real passwords, administrator credentials, private keys, VPN secrets, license keys, or full VMware disk files.