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

The Home Lab will consist of two VLANs. Lab net and Infected net. Each VLAN will be separated by a pfSense firewall. pfSesne will be configured to allow traffic from labnet to infected net but not the other way. pfSense will be configured with a VPN tunnel to a public VPN serivce. All outbound traffic from lab net OR infected net will be routed through the VPN. Of course pfSense will prevent any device on my home net from talking to anything on infected or lab net. Since all outbound traffic on infected net or lab net will be directed through the VPN tunnel, neither of those VLANs will be able to talk to anything on Home net either. This setup should provide logical separation and isolation of the lab net and infected net to protect my home devices from unintentional infection.

### Lab net

Lab net will be where most of the work takes place and will be where all of the lab services are hosted. My Kali and Windows dev boxes will be on this VLAN along with a Debian server that I use to host any services I need.

### Infected net

As it sounds Infected net will be the net where I can run machines of any flavor to host malicious or infected files/software. Infected net will ONLY be able to reach the internet, but I will be able to reach in

![Logical Network Diagram.jpg](Logical Network Diagram.jpg)

## Physical Network Diagram

One of the requirements was to create this solution without any additional hardware. So we have some decisions to make. I already have a physical server that I plan on utilizing for this setup. Since I don't want to purchase any additional hardware my plan is to run everything on this one server. Its a Debian box that runs some services for my family. Physical separation will be achieved using virtualization. From a security standpoint the physical separation is only as good as the hypervisor. As long as we trust the hypervisor we can trust our separation. The only true separation can be achieved using physically separate hardware, but even that is not perfect.

The hypervisor we are going to use is Virtual Box.

# Implement

## VirtualBox

## VPN

The glue that will help protect my home network from anything with lab net or infected net is the VPN.

## pfSense

## Kali