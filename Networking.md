There is an experimental [version](https://github.com/probonopd/MiniDexed/pull/747) of MiniDexed that adds networking support. (To get the latest experimental build, _scroll all the way down_ on that page and use the _latest_ "Build for testing".)

__NOTE:__ This functionality is not in the main release of MiniDexed yet. This page is a work in progress.

__NOTE:__ ⚠️ This is very insecure and should only be used in your private network in which you are the only user. Currently anyone on your network can access your MiniDexed device and can read the WLAN password in clear text from it. Furthermore, anyone with physical access to the microSD card in your Raspberry Pi can read the WLAN password in clear text.

## Ethernet and WLAN support

Circle, which MiniDexed is based on, has networking support for the following Raspberry Pi models:


| Model                             |             Ethernet             |                       WLAN                      |
|-----------------------------------|:--------------------------------:|:-----------------------------------------------:|
| Raspberry Pi Zero 2 W             |                ❌                 |                 ✔ (2.4GHz only)                 |
| Raspberry Pi 2 Model B            |                ✔                 |                        ❌                        |
| Raspberry Pi 3 Model A+           |                ❌                 |                ✔ (2.4 and 5GHz)                 |
| Raspberry Pi 3 Model B            |                ✔                 |                 ✔ (2.4GHz only)                 |
| Raspberry Pi 3 Model B+           |                ✔                 |                ✔ (2.4 and 5GHz)                 |
| Raspberry Pi 4 Model B            |                ✔                 |                ✔ (2.4 and 5GHz)                 |
| Raspberry Pi Compute Module 3, 3+ |                ❌                 |                        ❌                        |
| Raspberry Pi Compute Module 4     | ✔ (if provided by carrier board) | ✔ (if using a "WLAN" model, 2.4 and 5GHz) |
| Raspberry Pi 5                    |               tbc                 |                      tbc                         |

## Functionality

* rtpMIDI a.k.a. "AppleMIDI" (currently without DNS-SD service discovery a.k.a. "Bonjour", "Zeroconf")
* UDP MIDI
* FTP (e.g., to update without taking the microSD card out of the Pi)

## Configuration

In the file `minidexed.ini`, edit the configuration:

```
# Network
NetworkEnabled=1
NetworkDHCP=1
# NetworkType ( wifi ; ethernet )
NetworkType=wifi
```

Set `NetworkType` to either `wifi` for WLAN or `ethernet` for wired LAN.

Set `NetworkEnabled` to `1` if you would like to activate this feature.

In the file `wpa_supplicant.conf`, edit the configuration:

```
#
# wpa_supplicant.conf
#

#country=DE

network={
	ssid="my-ssid"
	psk="my-password"
	proto=WPA2
	key_mgmt=WPA-PSK
}
```

Uncomment the line `country=` and set the correct [country code for your location](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements). Replace `my-ssid` with the SSID of your WLAN and replace `my-password` with the password of your WLAN.

__NOTE:__ Failure to set the correct country code may result in inability to connect to certain WLANs, especially 5 GHz access points.

__NOTE:__ ⚠️ This is very insecure and should only be used in your private network in which you are the only user. Currently anyone on your network can access your MiniDexed device and can read the WLAN password in clear text from it. Furthermore, anyone with physical access to the microSD card in your Raspberry Pi can read the WLAN password in clear text.

If the network configuration is working, MiniDexed should show the IP address assigned to it via DHCP when booted:

![image](https://github.com/user-attachments/assets/c223a197-c613-4765-8277-ec96bfd5a89a)

You will need this IP address to connect to MiniDexed over the network.

## rtpMIDI

rtpMIDI (also known as  "AppleMIDI") allows you to send MIDI data from a host computer to MiniDexed.

This allows us to send MIDI e.g., from DAWs, Dexed on the PC, or even sysex for voices from the web browser using sites like [patches.fm](https://patches.fm).

It is also possible to use MiniDexed in conjunction with Dexed on a host computer. This allows you to send voices from Dexed to MiniDexed over the network, and to use Dexed as a GUI "programmer" for MiniDexed, meaning that any changes in Dexed are immediately reflected in MiniDexed.

### Windows

RTP-MIDI on Windows 11 using loopMIDI and rtpMIDI works very nicely as described [here](https://github.com/dwhinham/mt32-pi/wiki/Networking%3A-RTP-MIDI-%28AppleMIDI%29#windows). Playing MIDI from REAPER to MiniDexed over the network.

![image](https://github.com/user-attachments/assets/9b6555d5-a987-4b4e-86d0-dd18e21ead58)

and Dexed like this

![image](https://github.com/user-attachments/assets/b8ed0dee-d992-4028-a5c3-77147100d88e)

### macOS

* Open __Audio MIDI Setup__
* In the __MIDI Studio__ window, double-click __Network__
* In the __MIDI Network Setup__ window, __MiniDexed__ will appear after a while in "Directory". Set it up like below.

![mac](https://github.com/user-attachments/assets/cd7df89f-0ba2-4a90-a456-31ca87e14db4)

Tested with Logic Pro 9.1.8 on Mac OS X 10.6.8. Unfortunately GarageBand does not support sending MIDI data to external MIDI devices.

__NOTE:__ As DNS-SD service discovery a.k.a. "Bonjour", "Zeroconf" is currently disabled, you will need to enter the IP address of your MiniDexed device manually by clicking "+" under "Directory".

### Linux

[rtpmidid](https://github.com/davidmoreno/rtpmidid) should work, although it has not been tested yet.

## UDP MIDI

Like rtpMIDI, UDP MIDI also allows you to send MIDI data from a host computer to MiniDexed.

## FTP

FTP allows you to access the contents of the microSD card inside the Raspberry Pi over the network (e.g., to update the firmware and/or modify voices and performances without taking the microSD card out of the Raspberry Pi).

Username: `admin`, password: `admin`.

Unfortunately, the FTP clients built into Windows 11 and macOS are known not to work with the FTP implementation currently being used in MiniDexed. The following FTP clients are known to work:

* Total Commander for Windows
* WinSCP for Windows

## Limitations

* The FTP implementation is very rudimentary and does not work with all FTP clients, especially those built natively into operating systems. A more robust (S)FTP implementation would be welcome. A pull request enabling this would be appreciated
* FTP is always on. We should find a way to only enable it when required, either trough the menu system, or a pin configuration at boot time.  A pull request enabling this would be appreciated 
* Currently you can only send MIDI data from the host computer to MiniDexed, not the other way around. A pull request enabling this would be appreciated
* DNS-SD service discovery a.k.a. "Bonjour", "Zeroconf" is currently disabled. We hope that circle can be fixed upstream to allow for this feature without causing unwanted side effects such as "stuck notes"
* rtpMIDI session initiation is not implemented; mt32-pi can only be invited to be a participant in an existing session (you must create a session on a PC or other device that supports it, and invite MiniDexed to the session)
* MiniDexed can only participate in one rtpMIDI session at a time
* rtpMIDI journalling is not implemented, so it is not possible to recover from packet loss. A reliable network connection is required. If your network suffers from frequent packet loss/disconnections, this feature is probably not going to work well for you

## Acknowledgements

* [dwhinham/mt32-pi](https://github.com/dwhinham/mt32-pi) for creating networking support for circle
* [omersiar](https://github.com/omersiar) for porting networking support to MiniDexed