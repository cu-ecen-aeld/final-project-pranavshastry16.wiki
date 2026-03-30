# Embedded Linux Based WiFi Captive Portal Gateway

# Overview
My final project revolves around the implementation of a "captive portal" on an embedded platform. A captive portal is a web based authentication page where users who connect to the Wi-Fi network need to authenticate themselves to gain internet access.

## Motivation
Since childhood, I have been fascinated by those "Free Wi-Fi" open networks which serve the login page immediately after connecting to it. After authenticating on the captive portal page, we are served with internet access. I did a lot of research about 10 years ago on commercially available home routers in the market which had this feature and found out that almost no router gives this functionality with advanced control to the user. The only solutions available online was to flash the router firmware with a custom OpenWRT image for your model if it was available. This seemed like a herculean task for the 15 year old me. A few years later, I successfully achieved this functionality by using my computer as a DHCP server and gateway which manages the clients on the network. This is exactly what I am aiming to do, but on an embedded platform since an embedded implementation would make more sense because a full fledged computer is overkill for achieving this functionality.

## Goal
The goal of my project for this course would be to implement the gateway functionality on Raspberry Pi with a custom image developed using buildroot. From the demo perspective, I should be able to host a free wifi network to which members in the class can connect. They would be served with a captive portal upon connection and would need to authenticate to access the internet.

## The Bigger Picture
The implementation of this project can be looked at in two ways. The first way is an entire standalone setup where we just have a Raspberry Pi which does everything i.e. has the gateway functionality implemented and uses the inbuilt wifi adapter for implementing the wireless AP functionality. The second way to look at this project is where the Raspberry Pi behaves just as a gateway and the wireless handling is offloaded to an external access point which has dedicated hardware and firmware for handling wireless devices. I am going ahead with the second approach initially. This would allow me to implement the DHCP server, DNS routing, and client handling functionality on the Raspberry Pi which essentially behaves as a gateway. I would interface this Raspberry Pi with a commercial router configured to work slightly differently. I shall disable the DHCP server on the router which would make it behave in AP mode essentially behaving like a wireless switch. The Raspberry Pi will provide the DHCP service on the network and all of the gateway functionality.

![Approaches](https://github.com/user-attachments/assets/c77c963b-9e81-454c-b0b9-56a0768119a3)

To kickstart the project, I will be using approach 2 so that I have the basic functionality working. Once I have successfully implemented the captive portal functionality, I will explore switching to the onboard wifi adapter i.e. approach 1 but this can be considered as an extended extra credit work or future scope.

![Implementation Block Diagram](https://github.com/user-attachments/assets/e78a0e72-d63f-4868-80b8-9a7eeb744b18)


# Target Build System
Build System Chosen: **Buildroot**

I intend to use Buildroot as the target build system for this project. Buildroot is a good fit for this project because the final deliverable is a focused embedded Linux appliance rather than a general purpose Linux distribution. It also aligns well with the workflow used in prior course assignments and allows faster image generation and customization for Raspberry Pi based deployment.

# Hardware Platform
The primary hardware platform selected for this project is a **Raspberry Pi**. The Raspberry Pi is a practical choice for this project because it is widely supported by Buildroot, is suitable for embedded Linux prototyping, and has sufficient networking capability for implementing a captive portal gateway.

For the main implementation approach, the Raspberry Pi will act as the embedded Linux gateway while a commercial Wi-Fi router configured in Access Point mode will handle the wireless SSID broadcast and client association. The Raspberry Pi will connect to the router over Ethernet and will be LAN side facing to the AP.

Hardware expected for the project:
- Raspberry Pi 4 (4GB RAM)
- microSD card for image deployment
- commercial Wi-Fi router configured in AP mode
- Ethernet cables
- optional USB-to-Ethernet adapter for WAN-side internet connectivity during demo

I intend to source whatever of the above is available in the department. I shall source the remaining on my own which will most likely be the router and the USB to ETH converter.

# Open Source Projects Used
The following open source projects are expected to be used in this project beyond the base Buildroot packages used in assignments:

- **dnsmasq**  
  To provide DHCP server functionality and DNS service for connected clients.

- **iptables / netfilter**  
  To implement firewalling, NAT, traffic filtering, and redirection required for captive portal behavior.

- **NoDogSplash**  
  As the primary captive portal framework for handling client pre-authentication access restriction and post-authentication access enablement.

- **lighttpd** or **BusyBox httpd**  
  To serve the captive portal webpage and related assets.

- **hostapd**  
  May be used in the extended version of the project if the Raspberry Pi onboard Wi-Fi adapter is later used to host the SSID directly.

- **wpa_supplicant**  
  May be used if the Raspberry Pi connects as a Wi-Fi client to an upstream network for WAN access during testing or demo.

Above open source projects are subject to change during the course of the development of my project if it is deemed necessary.

# Previously Discussed Content
In a general sense, the following previously discussed course content will be used in this project:

- **Buildroot based embedded Linux image generation**  
  This will be the primary method used to create the Raspberry Pi image for the project.

- **Cross compilation and package integration**  
  Required to include networking and captive portal related packages in the generated image.

- **Root filesystem overlay**  
  Will be used to include project-specific configuration files, portal assets, and startup scripts.

- **Startup/init script integration**  
  Needed to automatically bring up gateway services such as DHCP, DNS, firewall rules, and portal services at boot.

- **Deployment to real hardware**  
  The project will be implemented and demonstrated on actual Raspberry Pi hardware rather than only in QEMU.

No major previous assignment code is currently planned to be directly reused, but the Buildroot workflow and system integration practices developed through the assignments will be reused.

# New Content
This project will cover several items not directly implemented in previous assignments:

### Items related to course themes but not implemented in assignments
- Integration of multiple networking services into a single embedded Linux image
- Real hardware networking configuration and validation
- Service orchestration for an appliance-style embedded Linux system

### New content beyond previously covered course material
- Captive portal implementation and traffic redirection
- DHCP and DNS integration for guest network onboarding
- Firewall and NAT rule design for unauthenticated vs authenticated clients
- Client session tracking and authentication state handling
- Web page based captive portal interaction
- Real device testing using phones and laptops as wireless clients

# Shared Material
This project does not reuse projects from any other coursework or previous semester final projects.

However, the project is guided by my general prior personal experimentation with captive portal concepts.

# Source Code Organization
This repository will serve as the primary repository for the project.

It is expected to contain:
- Buildroot configuration
- root filesystem overlay
- project-specific service configuration files
- captive portal webpage assets
- custom scripts
- project documentation and wiki pages

Buildroot implementation will be hosted in my final project repository:
- [final-project-pranavshastry16](https://github.com/cu-ecen-aeld/final-project-pranavshastry16)

Additional repositories are not currently planned for the proposal stage. If the project later requires separation of custom application code or reusable portal assets, that may be revisited.

# Group Overview
This is an individual project.

I, Pranav Shastry am the sole contributor responsible for system architecture, Buildroot integration, networking stack configuration, captive portal integration, testing, and documentation.

# Extra Credit Scope
This project has several features which can be put into the extra credit section. However, certain features are such that they have a very thin line in being categorized between extra credit or future scope. Therefore, the following are the identified extra credit opportunities which are listed in order of increasing difficulty. Entries in the last could even overlap with future scope opportunities.
- Implement an admin portal for monitoring client parameters like connected users, MAC IDs, session times, force disconnect, blacklist device, whitelist device
- Use onboard WiFi adapter for WAN side traffic routing
- Use onboard WiFi adapter for LAN side traffic routing and therefore successfully implement approach 1
- After implementing approach 1, successfully handle multiple devices connecting to the network

# Schedule Page
[Project Schedule](https://github.com/users/pranavshastry16/projects/1/views/1)