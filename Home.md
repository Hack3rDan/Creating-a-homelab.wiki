Welcome to the Creating-a-honelab wiki!

# Begin with the end in mind
My goal is to create an isolated network that can be used for pen testing, malware analysis, reverse engineering, and software development. My requirements may change overtime and I will keep this wiki updated periodically to reflect those changes.

Requirements:
* must use existing hardware
* Kali Linux
* Must be isolated from the rest of my network (I.e. no chance that malware in the lab could infect my other devices)
* must be accessible from anywhere
* must be accessible from phone, laptop, or tablet
* wherever possible, must use FOSS (Free Open Source Software)

# Start with Why
In short I needed an environment to conduct my research without the risk of exposing the rest of my home network to whatever I am working on. Funds for this project are limited, although I have a pretty powerful server, so I wanted to do this without purchasing additional hardware.

# Design

## Logical Network Diagram

The Home Lab will consist of two VLANs. Lab net and Infected net. Each VLAN will be separated by a pfSense firewall. pfSesne will be configured to allow traffic from labnet to infected net but not the other way. pfSense will be configured with a VPN tunnel to a public VPN serivce. All outbound traffic from lab net OR infected net will be routed through the VPN. Of course pfSense will prevent any device on my home net from talking to anything on infected or lab net. 

### Lab net

Lab net will be where most of the work takes place and will be where all of the lab services are hosted. My Kali and Windows dev boxes will be on this VLAN along with a Debian server that I use to host any services I need.

### Infected net

As it sounds Infected net will be the net where I can run machines of any flavor to host malicious or infected files/software. Infected net will ONLY be able to reach the internet, but I will be able to reach in

![Logical Network Diagram.jpg](Logical Network Diagram.jpg)

## Physical Network Diagram

# Implement

## VirtualBox

## VPN

The glue that will help protect my home network from anything with labnet or infected net is the VPN.

## pfSense

## Kali