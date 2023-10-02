<p align="center">
<img src="https://github.com/PlatinumVoyager/BrightStar/assets/116006542/3aea9ba5-9c1d-4769-8ed1-445dad75d5b7"/>
</p>

<p align="center"><i>"Gaze above and know this..all stars eventually die out."</i></p>

# About

**BrightStar** is a SSDP (Simple Service Discovery Protocol) framework aimed at analyzing HTTPU (HTTP UDP) responses received from the LAN (Local Area Network). It utilizes the deployment of *SSDP Discover* messages to the local administrative scope multicast address (channel) which is by default on **most** networks: "*239.255.255.250:1900*"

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
For more technical information visit: [RFC:6886 (SSDP)](https://www.rfc-editor.org/rfc/rfc6886.txt)


<br/>

# Setup

On a Debian based distribution run the following in your default terminal environment (teletype device):

_Acquire the primary source files_: 
   * `git clone https://github.com/PlatinumVoyager/BrightStar.git && cd BrightStar`

_Build the main modules and install to the `bin` directory_: 
   * `./install.sh`

_Then execute_:
   * `./bin/BRIGHTSTAR --help`

Which should send the following informational text to stdout (standard output):
```
BRIGHTSTAR v0.9.1 (WireEye 2023)

OPERATIONAL HELP
================

-h/--help		show operational support for BRIGHTSTAR
--console		interact with operator console through current process
```

# Usage
Using the BRIGHTSTAR SSDP framework requires _zero_ previous experience in setting up and or using WireEye. BRIGHTSTAR is a sub-module of the WireEye tool-suite. BRIGHTSTAR is *NOT* a GUI (_Graphical User Interface_) based application. It is a CLI (_Command Line Interface_) based toolset aimed at LAN device data propagation.

### Interacting with the locally bound process
You must initialize BRIGHTSTAR with the following command:
+ `./bin/BRIGHTSTAR --console`

```
[*] Invoking primary identifier => "--console"
[+] BRIGHTSTAR::Info => Console initialized

BRIGHTSTAR v0.9.1 (WireEye 2023)
Console Access Time: 12:00:00 PM

"I have a feeling we're not in Kansas anymore."

HELP/? to display options

[BRIGHTSTAR:0]>
```
This is known as the "_Primary Execution Interface_" (PEI). Upon loading the _PEI_ you must call "_invoke_" if you wish to use the built-in SSDP module (HTTPU-DISCOVERY). Calling "_invoke_" loads the **_INVOKE System Subshell_** which is the primary console interface for loading and setting target modules to use for local network reconnaissance. Thus execute the following:
+ `[BRIGHTSTAR:0]> invoke`

Results in:
```
[*] Invoking primary identifier => "invoke"

INVOKE System Subshell version 3.3

HELP/? to display options

[SUBSHELL:#SSDP]> ?

COMMANDS
========

help/?		display this message indicator for usage information
targets		display maintained information about operational search targets

setmod
	set auxiliary module to load for primary operation

	load		load primary configuration information (REQUIRED)
	list/?		list supported importable engagement modules
	<name>/<id>	set the primary engagement module/id to use

back		return to the primary operator console (BRIGHTSTAR)
clear		clear the current console buffer (stdout)
quit/q/exit	exit the console application and close stdin
```

### Invoke System Subshell
The **_INVOKE System Subshell_** (ISS) is the inline subshell used for loading the statically configured base _TOML_ configuration files into memory, which are needed by BRIGHTSTAR when setting predefined module options to custom operator defined values.

To begin using the core feature set of BRIGHTSTAR you must load the configuration files into system memory by executing `setmod load`:
```
[SUBSHELL:#SSDP]> setmod load
[*] BRIGHTSTAR::Info => Loading configuration files from primary source location on FS (file system)
	[CONFIG] Loaded TOML data stream from file "src/config/defaultcfg.toml" successfully
	[CONFIG] Loaded TOML data stream from file "src/modules/mods.toml" successfully 
```
Once these files are properly initialized within the virtually allocated memory space of the calling process you can now execute `setmod list` to obtain a listing of the currently supported modules that BRIGHTSTAR has to offer:
```
[SUBSHELL:#SSDP]> setmod list

 ID   Name              Description                                                      
---- ----------------- ------------------------------------------------------------------
 1    httpu-discovery   Discover SSDP controllers on the local area network via HTTP UDP 
```

### Getting to the goodies
To pass to the final stage of BRIGHTSTAR in regards to SSDP Discovery you need to set the primary scope (ISS) to the _ID value_ or _Name value_ of the targeted module to use via `setmod 1` or `setmod httpu-discovery`:
```
[SUBSHELL:#SSDP]> setmod 1
[+] BRIGHTSTAR::Info => Module found. Loading statically stored engagement information:

	Name: httpu-discovery
	Info: Discover SSDP controllers on the local area network via HTTP UDP

[MODULE:#SSDP(httpu-discovery)]$ ?

COMMANDS
========

help/?	display this inline module information buffer to stdout
set
	set OPTION to operator supplied VALUE (i.e, "set <OPTION> <VALUE>")

	0_ALL	return all fields to their default values

show
	show ALL (default) current module values or "show <OPTION>"

	targets		show supported SSDP header search targets
	<OPTION>	display information about the targeted modules OPTION

clear		clear the current console buffer (stdout)
back		return to the invoke SUBSHELL console (BRIGHTSTAR:#SSDP)
init/start/run	stage the primary execution method (main module) to an ACTIVE state
```

<br/>

# Features
+ TAB Completion via the [GNU libreadline](https://tiswww.case.edu/php/chet/readline/rltop.html) library
  + All separate console instances of the BRIGHTSTAR SSDP framework have individual character buffers with respects to their supported commands

+ Advanced table formation via the [libfort](https://github.com/seleznevae/libfort) library by [seleznevae](https://github.com/seleznevae) on Github
+ Command history traversal (_Utilize the arrow keys to sift through previous commands_)
  + A quantitative amount amassing up to **100** individual commands can be saved for usage indefinitely 

+ Modular interface for setting up SSDP Discovery messages
  + Generous boundary limited modifiable options when building the SSDP Discovery message

+ Interchangeable value declarations on _httpu-discovery_ module setup via a base _TOML_ configuration file
  + _Can be found under_ `src/config/defaultcfg.toml`

<br/>

# Future Roadmap

- [x] Build primary module for SSDP discovery over LAN.
- [ ] Integrate core SQLite functionality.
- [ ] Extend HTTPU-DISCOVERY to support additional quality of life feature sets.
  - [ ] Add MAXCOUNT _TOML_ configuration parameter to support limiting ingress HTTPU unicast responses printed to stdout.
- [ ] Upon loading base configuration files (modules, and default values for SSDP operations) display file stats below
    including a SHA256 sum, generic EXIF (_Exchangeable Image File Format_) data, etc.

<br/>
