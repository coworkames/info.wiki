The network

## Wireless network
The wireless network is served by an Apple Airport Extreme that supports most common wireless protocols up to and including AC.


### Wireless SSID and Password
- SSID: iso-form
- Password: 5152334086
- Wireless Security: WPA2 Personal


# Nerdy details of the network.

The internet service as of 20170908 is provided by CenturyLink as a 20 meg down and 4 up service that is delivered over a bonded pair.

The DSL Modem from CenturyLink

In Office C, currently occupied by Videxio, the green wire coming out of the South-West corner serves as the main service point for the upstairs wired and wireless networks.

The service is delivered from CenturyLink on Binding posts 8 & 9.


## Enabling QOS for VOIP and Video Devices.

AF41 tagging has been enabled for Audio and Video priority on the network.


### Recommended settings for Cisco Telepresence Devices:
|                       | PHB         | DSCP (Diffserv Value) |
| --------------------- | ----------- | --------------------- |
| Video and Audio Media | AF41        | 34                    |
| Signaling             | CS3         | 24                    |
| Data                  | AF21        | 18                    |
| NTP                   | Best Effort | 0                     |
| ICMPv6                | Best Effort | 0                     |


### Sample API for Cisco Telepresence:
```
xConfiguration Network 1 QoS Diffserv Audio: 34
xConfiguration Network 1 QoS Diffserv Data: 18
xConfiguration Network 1 QoS Diffserv ICMPv6: 0
xConfiguration Network 1 QoS Diffserv NTP: 0
xConfiguration Network 1 QoS Diffserv Signalling: 24
xConfiguration Network 1 QoS Diffserv Video: 34
xConfiguration Network 1 QoS Mode: Diffserv
```
