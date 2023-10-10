<p align="center">
<img src="https://github.com/PlatinumVoyager/BrightStar/assets/116006542/3aea9ba5-9c1d-4769-8ed1-445dad75d5b7"/>
</p>

<p align="center"><i>"Gaze above and know this..all stars eventually die out."</i></p>

[![asciicast](https://asciinema.org/a/612991.svg)](https://asciinema.org/a/612991)

# About

**BrightStar** is a SSDP (Simple Service Discovery Protocol) framework aimed at analyzing HTTPU (HTTP UDP) responses received from the LAN (Local Area Network). It utilizes the deployment of *SSDP Discover* messages to the local administrative scope multicast address (channel) which is by default on **most** networks: "*239.255.255.250:1900*"

<br/>


# What is SSDP?
More precisely the *Simple Discovery Service Protocol* is an HTTP over UDP based protocol in which UPnP (Universal Plug n (and) Play) capable devices that are addressed to a LAN invoke the capability to perform automatic service setup, configuration and discovery. Upon establishing a proper Internet Protocol address these devices known as **_SSDP Controllers_** advertise their presence on a network by sending *HTTPU NOTIFY* (NOTIFY * HTTP/1.1) messages to the local administrative multicast scope address (239.255.255.250:1900). SSDP Controllers will wait (listen) on a IPv4 UDP based socket that is registered to receive multicast messages from the reserved SSDP scope address and send an _HTTP UDP unicast_ response message to the **_SSDP Control Point_** that originally initiated the SSDP (_HTTP UDP multicast_) Discovery (M-SEARCH * HTTP/1.1) message.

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
M-SEARCH * HTTP/1.1\r\n
Host:239.255.255.250:1900\r\n
ST:ssdp:all\r\n
MX:1\r\n
MAN:"ssdp:discover"\r\n
\r\n
```
For more technical information visit: [RFC:6886 (SSDP)](https://www.rfc-editor.org/rfc/rfc6886.txt)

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
+ Ingress SSDP Discovery unicast response rate limiting (_set MAX responses to print to stdout_)

<br/>

# Setup
At the current time of development BRIGHTSTAR has **ONLY** been tested on two different architectures.
  1. Debian ([x86_64](https://en.wikipedia.org/wiki/X86-64))
  1. Android ([AArch64](https://en.wikipedia.org/wiki/AArch64))
  1. Windows ([64/32 bit](https://github.com/PlatinumVoyager/BrightStar/wiki/Windows-Support))

## Debian
On a Debian based distribution run the following in your default terminal environment (teletype device):

_Acquire the primary source files_: 
   * `git clone https://github.com/PlatinumVoyager/BrightStar.git && cd BrightStar`

_Build the main modules and install to the `bin` directory_: 

**NOTE:** If you already have the "_libreadline8_", "_readline-common_" and "_libreadline-dev_" packages installed you can skip prompting for install via "_apt_" by calling: `./install.sh --skip-install=yes` otherwise:
   * `./install.sh`

## Android
Using an Android device? No root (superuser) access needed.
<p align="left">
    <img src="https://github.com/PlatinumVoyager/BrightStar/assets/116006542/c53ad851-ef16-42de-8a81-afcd69e4006d"/>
</p>

<p align="left">
<img src="https://github.com/PlatinumVoyager/BrightStar/assets/116006542/96e135dc-c67f-494f-a7ba-0b370fda1dd2"/>
</p>

<p align="left">You can still utilize BrightStar by installing <a href="https://userland.tech/">User LAnd</a> with <a href="https://www.kali.org/docs/troubleshooting/common-minimum-setup/">Kali Linux</a>.</p>

<br/>
<br/>

_Initial Setup_:
  1. Launch the **UserLAnd** application.
  1. Locate "**Kali**" under "_Distribution_" within the main startup view.
     * Click on "Kali" to install system files.
       * _NOTE_: This operation may take some time as it is downloading critical system information files for the OS.
  1. Locate "*Sessions*" at the bottom of the main startup view and click "Kali (ssh) -> apps" to launch an isolated instance.
  1. Under the default /bin/bash TTY (teletype) prompt execute:
      * `sudo apt update -y && sudo apt upgrade`
      * `sudo apt install gcc make git -y`

  1. Change your current working directory to `$HOME` via `cd $HOME/`.
      * Once your your current working directory is $HOME choose a path to save this repository to.
      * Example: `cd $HOME && mkdir github` then:
          ```cd github && git clone https://github.com/PlatinumVoyager/BrightStar.git && cd BrightStar```
  1. Install BRIGHTSTAR.
      * `./install.sh`

## Windows
To build the BRIGHTSTAR SSDP framework inside of a Windows based environment please follow the build instructions [here](https://github.com/PlatinumVoyager/BrightStar/wiki/Windows-Support).

<br/>

# Usage
Using the BRIGHTSTAR SSDP framework requires _zero_ previous experience in setting up and or using WireEye. BRIGHTSTAR is a sub-module of the WireEye tool-suite. BRIGHTSTAR is *NOT* a GUI (_Graphical User Interface_) based application. It is a CLI (_Command Line Interface_) based toolset aimed at LAN device data propagation.

### Interacting with the locally bound process

You must initialize BRIGHTSTAR with the following command:
+ `./bin/BRIGHTSTAR` or `./bin/BRIGHTSTAR --console`

```
[+] BRIGHTSTAR::Info => Console initialized

BRIGHTSTAR v0.9.1 (WireEye 2023)
Console Access Time: 12:00:00 PM

"I have a feeling we're not in Kansas anymore."

HELP/? to display options

[BRIGHTSTAR:0]>
```

This is known as the "_Primary Execution Interface_" (PEI). Upon loading the _PEI_ you must call "_invoke_" if you wish to use the built-in SSDP module (HTTPU-DISCOVERY). 


### Diving deeper into the Abyss: Invoke System Subshell
Calling "_invoke_" loads the **_INVOKE System Subshell_** which is the primary console interface for loading and setting target modules to use for local network reconnaissance. Thus execute the following:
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

The **_INVOKE System Subshell_** (ISS) is the inline subshell used for loading the statically configured base _TOML_ configuration files into memory, which are needed by BRIGHTSTAR when setting predefined module options to custom operator defined values.


### Staging the main module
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

To pass to the final stage of BRIGHTSTAR in regards to SSDP Discovery you need to stage the primary execution method to an active state by setting the primary scope (ISS) to the _ID value_ or _Name value_ of the targeted module to use via `setmod 1` or `setmod httpu-discovery`:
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

show/ls/dir
		show available default current module values or "show <OPTION>"

	targets		show supported SSDP header search targets
	<OPTION>	display information about the targeted modules OPTION

clear		clear the current console buffer (stdout)
back		return to the invoke SUBSHELL console (BRIGHTSTAR:#SSDP)
init/start/run	stage the primary execution method (main module) to an ACTIVE state
```

### Getting to the goodies
To start building your custom SSDP (HTTP UDP) Discovery message you can either start by calling `set` or `show`. Calling the `show` command will list the default options loaded from memory. Calling the `set` command will replace the default/generic value to the operator (you) defined value of the 3rd argument passed to `set`. For example..

To show all defined default values execute `show`:
```
[MODULE:#SSDP(httpu-discovery)]$ show

 Option    Description                                                                       Value           
--------- --------------------------------------------------------------------------------- -----------------
 PORT      primary port of target multicast domain                                           1900            
 MSA       local administrative multicast scope address for SSDP (HTTP/UDP)                  239.255.255.250 
 SOCKT     maximum SO_RCVTIMEO (SOL_SOCKET) timeout duration in seconds                      120             
 SSDPMX    maximum interval for server "wait" response duration in seconds                   1               
 PMX       the maximum amount of packets to send into the target multicast domain            3               
 ST        the engagement string for the root control point via HTTP M-SEARCH header         ssdp:all        
 MANEXT    mandatory extension string for the root control point (must be "ssdp:discover")   ssdp:discover   
 RECVMAX   the amount of unicast SSDP response messages to print to stdout before exiting    0 (unlimited)
```
This listing shows the minimum options required to execute the primary module successfully. You can set/target an option to change by calling `set <OPTION> <VALUE>` according to the boundaries imposed on that option. Boundaries are essentially limiting factors when it comes to setting custom values to prevent obscure or unsupported input from being supplied by the end user (i.e, operator, you). 

An example wherein you set the _Search Target_ from "_ssdp:all_" to a predefined value such as "__upnp:rootdevice__" would look like the following:
```
[MODULE:#SSDP(httpu-discovery)]$ set ST upnp:rootdevice
[*] Loading supported search target strings into memory
[+] Target array positioned in memory at 0x560a1e4c8dc0

ST => "upnp:rootdevice"
[MODULE:#SSDP(httpu-discovery)]$ 
```

The caveat to this is that you can **ONLY** supply supported Search Target strings to `set ST <VALUE>`. To learn about the supported _Search Target strings_ you can call `show targets` within _httpu-discovery_ or by calling `targets` within the _INVOKE System Subshell_.

Running `show targets` would produce the following output to stdout:
```
[MODULE:#SSDP(httpu-discovery)]$ show targets

┌────┬────────────────────────────────────────────────────────┐
│ ID │ SEARCH TARGET                                          │
├────┼────────────────────────────────────────────────────────┤
│ 1  │ ssdp:all                                               │
│ 2  │ upnp:rootdevice                                        │
│ 3  │ urn:schemas-upnp-org:device:WANConnectionDevice:1      │
│ 4  │ urn:schemas-upnp-org:device:WANCommonInterfaceConfig:1 │
│ 5  │ urn:schemas-upnp-org:device:InternetGatewayDevice:1    │
│ 6  │ urn:schemas-upnp-org:device:InternetGatewayDevice:2    │
│ 7  │ urn:schemas-upnp-org:device:MediaServer:1              │
│ 8  │ urn:schemas-upnp-org:device:MediaServer:2              │
│ 9  │ urn:schemas-upnp-org:device:MediaServer:3              │
│ 10 │ urn:schemas-upnp-org:device:MediaServer:4              │
│ 11 │ urn:schemas-upnp-org:device:MediaRenderer:1            │
│ 12 │ urn:schemas-upnp-org:device:MediaRenderer:2            │
│ 13 │ urn:schemas-upnp-org:device:MediaRenderer:3            │
│ 14 │ urn:schemas-upnp-org:device:BinaryLight:1              │
│ 15 │ urn:schemas-upnp-org:device:DimmableLight:1            │
│ 16 │ urn:schemas-upnp-org:device:TemperatureSensor:1        │
│ 17 │ urn:schemas-upnp-org:device:AlarmClock:1               │
│ 18 │ urn:schemas-upnp-org:device:ContentDirectory:1         │
│ 19 │ urn:schemas-upnp-org:device:ContentDirectory:2         │
│ 20 │ urn:schemas-upnp-org:device:ContentDirectory:3         │
│ 21 │ urn:schemas-upnp-org:device:ContentDirectory:4         │
│ 22 │ urn:schemas-upnp-org:device:PrintQueue:1               │
└────┴────────────────────────────────────────────────────────┘
```

Additionally you can also define which option you would like to view when calling `show`. To engage in viewing a targeted option you would call `show <OPTION>` which would display the currently set value. For example, to show the recently set _Search Target_ (ST) you can execute the following command `show ST`:

```
[MODULE:#SSDP(httpu-discovery)]$ show ST
SEARCH TARGET
=============
                                                                                               
  Description                                                                 Value            
  the engagement string for the root control point via HTTP M-SEARCH header   upnp:rootdevice

[MODULE:#SSDP(httpu-discovery)]$
```

If you've made it this far into the process of using BRIGHTSTAR you are prepared to send your SSDP Discover message to the local administrative multicast scope address (channel). To do so you can call either `start`, `init` or `run`:
```
[MODULE:#SSDP(httpu-discovery)]$ run
[+] BRIGHTSTAR::Info => static iteration over optional values completed

CURRENT OPTIONS
===============

	Name		Value
	----		-----
	MSA		239.255.255.250
	PORT		1900
	ST		upnp:rootdevice
	SSDPMX		1
	PMX		3
	TIMEOUT		120
	RECVMAX		0

[+] Executing => "./modules/bin/httpu-discovery.mod 239.255.255.250 1900 upnp:rootdevice 1 3 120 0"
[*] Sending target message:
"
M-SEARCH * HTTP/1.1
Host:239.255.255.250:1900
ST:upnp:rootdevice
MX:1
MAN:"ssdp:discover"

"
to scope multicast address 239.255.255.250:1900

Press <ENTER> to send device traffic relay || Press <CTRL + c> to abort...
```

This will begin the main relay methods of HTTPU-DISCOVERY and send directed HTTP UDP messages to the reserved SSDP multicast channel either set to the default source address and port values or to the predefined specified operator values.

Upon a successful run you should see the following output displayed to stdout:
```
[+] SENT HTTPU SSDP M-SEARCH MESSAGE TO MULTICAST SCOPE ADDRESS #1
[+] SENT HTTPU SSDP M-SEARCH MESSAGE TO MULTICAST SCOPE ADDRESS #2
[+] SENT HTTPU SSDP M-SEARCH MESSAGE TO MULTICAST SCOPE ADDRESS #3

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ HTTPU-REPLY #1 => 192.168.0.129:2367                            ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃ HTTP/1.1 200 OK                                                 ┃
┃ CACHE-CONTROL: max-age=1800                                     ┃
┃ DATE: Sep, 12 2023 07:59:53 GMT                                 ┃
┃ EXT:                                                            ┃
┃ LOCATION: http://192.168.0.129:1900/main.xml                    ┃
┃ SERVER: LG TV/latest UPnP/1.0 LG TV 5AU78C/latest               ┃
┃ ST: upnp:rootdevice                                             ┃
┃ USN: uuid:fa3b9531-b43d-41fc-d43c-c5f7b89d8a5d::upnp:rootdevice ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ HTTPU-REPLY #2 => 192.168.0.1:9809             ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃ HTTP/1.1 200 OK                                ┃
┃ CACHE-CONTROL: max-age=1800                    ┃
┃ DATE: Sep, 12 2023 08:00:00 GMT                ┃
┃ EXT:                                           ┃
┃ LOCATION: http://192.168.0.1:1900/igd.xml      ┃
┃ SERVER: TPLINK/0AU5 UPnP/1.0 TPLINK/latest     ┃
┃ ST: uuid:fcab4233-a53f-31ca-a51d-7a5eb19d8a3e  ┃
┃ USN: uuid:fcab4233-a53f-31ca-a51d-7a5eb19d8a3e ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛

```


<br/>

# Future Roadmap

- [x] ~Build primary module for SSDP discovery over LAN.~
- [ ] Integrate core SQLite functionality.
- [ ] Extend HTTPU-DISCOVERY to support additional quality of life feature sets.
  - [x] ~Add RECVMAX _TOML_ configuration parameter to support limiting ingress HTTPU unicast responses printed to stdout.~
  - [ ] Add unicast SSDP discover response relay feature (<_saved_output_> | less)
- [ ] Upon loading base configuration files (modules, and default values for SSDP operations) display file stats below
    including a SHA256 sum, generic EXIF (_Exchangeable Image File Format_) data, etc.

<br/>
