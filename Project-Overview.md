# Embedded Linux Based WiFi Captive Portal Gateway

# Overview
My final project revolves around the implementation of a "captive portal" on an embedded platform. A captive portal is a web based authentication page where users can authenticate for some service they need.

## Motivation
Since childhood, I have been fascinated by those "Free Wi-Fi" network which serve the login page immediately after connecting to it. After authenticating on the captive portal page, we are served with internet access. I did a lot of research about 10 years ago on commercially available home routers in the market which had this feature and found out that almost no router gives this functionality with advanced control to the user. The only solutions available online was to flash the router firmware with a custom OpenWRT image for your model if it was available. This seemed like a herculean task for the 15 year old me. A few years later, I successfully achieved this functionality by using my computer as a DHCP server and gateway which manages the clients on the network. This is exactly what I am aiming to do, but on an embedded platform since an embedded implementation would make more sense because a full fledged computer is overkill for achieving this functionality.

## Goal
The goal of my project for this course would be to implement the gateway functionality on raspberry pi with a custom image developed using buildroot. From the demo perspective, I should be able to host a free wifi network to which members in the class can connect. They would be served with a captive portal upon connection and would need to authenticate to access the internet.

## The Bigger Picture
The implementation of this project can be looked at in two ways. The first way is an entire standalone setup where we just have a raspberry pi which does everything i.e. has the gateway functionality implemented and uses the wifi chipset for implementing the wifi network. The second way to look at this project is where the raspberry pi behaves just as a gateway and the wireless handling is offloaded to an access point. I am going ahead with the second approach initially. This would allow me to implement the DHCP server, DNS routing, and client handling functionality on the rasberry pi which essentially behaves as a gateway. I would interface this raspberry pi with a commercial router in a slightly peculiar setup. I shall disable the DHCP server on the router which would make it behave in AP mode essentially behaving like a wireless switch. The raspberry pi will provide the DHCP service on the network and all of the gateway functionality.

![Approaches](https://github.com/user-attachments/assets/c77c963b-9e81-454c-b0b9-56a0768119a3)

To kickstart the project, I will be using approach 2 so that I have the basic functionality working. Once I have successfully implemented the captive portal functionality, I will explore switching to the onboard wifi adapter i.e. approach 1 but this can be considered as an extended extra credit work or future scope.

![Implementation Block Diagram](https://github.com/user-attachments/assets/e78a0e72-d63f-4868-80b8-9a7eeb744b18)


# Target Build System
Build System Chosen: **Buildroot**

I intend to use Buildroot as the target build system for this project. Buildroot is a good fit for this project because the final deliverable is a focused embedded Linux appliance rather than a general purpose Linux distribution. It also aligns well with the workflow used in prior course assignments and allows faster image generation and customization for Raspberry Pi based deployment.

# Hardware Platform
TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.