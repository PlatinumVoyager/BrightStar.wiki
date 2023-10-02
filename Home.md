
![image](https://github.com/PlatinumVoyager/BrightStar/assets/116006542/3aea9ba5-9c1d-4769-8ed1-445dad75d5b7)

# About

**BrightStar** is a SSDP (Simple Service Discovery Protocol) framework aimed at analyzing HTTPU (HTTP UDP) responses received from the LAN (Local Area Network). It utilizes the deployment of *SSDP Discover* messages to the local administrative scope multicast address (channel) which is by default on **most** networks: "*239.255.255.250:1900*"


<img src="https://github.com/PlatinumVoyager/BrightStar/assets/116006542/1bbd88a4-1b86-4f77-b34f-b1f7d4d7c07b" width="650" height="250"/>

<br/>

# What is SSDP?
More precisely the *Simple Discovery Service Protocol* is an HTTP over UDP based protocol in which UPnP (Universal Plug n (and) Play) capable devices that are addressed to a LAN invoke the capability for automatic service setup, configuration and discovery. Upon establishing a proper Internet Protocol address these devices known as **_SSDP Controllers_** advertise their presence on a network by sending *HTTPU NOTIFY* (NOTIFY * HTTP/1.1) messages to the local administrative multicast scope address (239.255.255.250:1900). SSDP Controllers will wait (listen) on a IPv4 UDP based socket that is registered to receive multicast messages from the reserved SSDP scope address and send an _HTTP UDP unicast_ response message to the **_SSDP Control Point_** that originally initiated the SSDP (_HTTP UDP multicast_) Discovery (M-SEARCH * HTTP/1.1) message.

### Discovery 

Consequently an **_SSDP Control Point_** is a device sending the HTTP UDP multicast (M-SEARCH * HTTP/1.1) message to the reserved local administrative SSDP scope address. This device is maintained externally by a human source, or via network induced automation. Within the bounds of the multicast HTTP UDP message sent to the multicast scope address, the following HTTP headers that MUST be included to be successfully processed by the SSDP Controller are as follows:
 * Initial HTTP header (usually = M-SEARCH)
 * Host - The IANA reserved multicast scope address: **_239.255.255.250:1900_**
 * ST - The URI (_Uniform Resource Identifier_) or scheme used to target specific network services that _may_ be offered by a SSDP Controller on the local area network. 
 * MX - The maximum amount of time in seconds in which the remote SSDP Controller will wait upon before sending the initial HTTP UDP unicast response to the SSDP Control Point, thus preventing a unicast based ingress of network traffic to the CP's NIC (_Network Interface Card_).
 * MAN - The _Mandatory Extension Declaration_ or MAN for short is a dynamic extension of an HTTP client. Most notably in the case of SSDP (MAN = "ssdp:discover") the mandatory extension is used to declare that the SSDP Control Point is pointing towards an HTTP UDP M-SEARCH request. The INTERNET-DRAFT for "_Mandatory Extensions in HTTP_" can be found [here](https://www.w3.org/Protocols/HTTP/ietf-http-ext/draft-frystyk-http-mandatory).

#### Generic M-SEARCH message
The following generic HTTP UDP multicast message is defined as:
```
M-SEARCH * HTTP/1.1
Host:239.255.255.250:1900
ST:ssdp:all
MX:1
MAN:"ssdp:discover"

```

# Setup

On a Debian based distribution run the following in your default terminal environment (teletype device):

_Acquire the primary source files_: 
   * `git clone https://github.com/PlatinumVoyager/BrightStar.git && cd BrightStar`

_Build the main modules and install to the `bin` directory_: 
   * `./install.sh`

_Then execute_:
   * `./bin/BRIGHTSTAR --help`

Which should send the following informational text to stdout (standard out):
```
BRIGHTSTAR v0.9.1 (WireEye 2023)

OPERATIONAL HELP
================

-h/--help		show operational support for BRIGHTSTAR
--console		interact with operator console through current process
```

# Usage

Work in progress. _Stand by_.

<br/>

For more technical information visit: [RFC:6886 (SSDP)](https://www.rfc-editor.org/rfc/rfc6886.txt)
