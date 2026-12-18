# WSPRSonde8 (WS8) User Documentation

```{contents} Table of Contents
:local:
:depth: 1
```

## Introduction

The analysis of WSPR and FST4W signals plays a key role in space weather research. The enclosed WSPRSonde transmitting system, part of the HamSCI Personal Space Weather Station (PSWS) project, will transmit precise signals across a wide swath of the shortwave radio spectrum. Hundreds of receiving stations will collect and record those signals, generating propagation data for use by the amateur radio community, citizen scientist volunteers and professional researchers, worldwide. By agreeing to host a WSPRSonde system, you are contributing directly to space weather research. HamSCI thanks you for your efforts.

## Instrument Description

The WSPRSonde8 is a GPS-disciplined digital beacon transmitter developed by Turn Island Systems (TIS). It produces time and frequency locked WSPR and/or FST4W transmissions. As configured by HamSCI, it will transmit 1-watt signals on eight different ham bands: 10, 12, 15, 17, 20, 30, 40 and 80 meters. Remote monitoring and control are possible via the Raspberry Pi (RPi) single board computer plus an Internet connection.

(before-proceeding)=
## Before Proceeding

You should have worked with someone at HamSCI to create an account (username, password, two factor authentication) at [meshcentral.hamsci.org](https://meshcentral.hamsci.org). A remote connection to the RPi's Desktop and Terminal window will allow you to 'talk' with the WS8. Further, it will alleviate the need for a dedicated keyboard, mouse and monitor. A remote connection can be established over most any device (phone, tablet, home computer) running a Web browser, allowing you, the host, to verify the WS8 status, start/stop transmissions and much more. If you don't have a MeshCentral account, please contact HamSCI to establish one.

## Packing List

- WSPRSonde8 (WS8) with a WS number, such as WS-00X. Remember that number.
- Nine-Band Filter Combiner (FC)
- SMA-M to SO239 cable/adapter (6 inch or longer)
- 10 SMA-M/M coaxial cables (12 inch)
- WSPRSonde Power Supply (wall wart)
- Raspberry Pi 3B with pre-configured SD card and enclosure
- Raspberry Pi accessories (micro-USB power supply, M-M HDMI cable)
- GPS Disciplined Oscillator (including GPS antenna, USB A-C cable)
- USB A-B Cable

## Optional Antenna System

*May be shipped separately.*

- Multiband End Fed Half Wave Antenna
- RG-8X Coaxial cable; length _________

## Connections

**Step 1.** Connect WS Output 1 to the 80 input on the Filter/Combiner. Due to the stiff nature of the cables, a certain amount of 'finesse' may be required to seat the connectors without cross threading them. Wiggling the cable end while tightening may help.

**Step 2.** Connect WS Output 2 to the 40 input, 3 to 30, 4 to 20, 5 to 17, 6 to 15, 7 to 12 and 8 to 10. (The Filter/Combiner port labeled '6' is not used.)

**Step 3.** Lightly tighten all SMA cable ends with an 8 mm wrench. Do not rely on finger-tightened connections: they often become intermittent.

```{note}
The GPSDO was configured by HamSCI before your system was shipped, so it can be wired into the system now. Both GPSDO ports, 1 and 2, were configured to generate a 10 MHz signal.
```

**Step 4.** Attach the GPS AUX connector to the GPS input on the Bodnar GPSDO.

**Step 5.** Attach the 10 MHz Ref In connector to Output 2 on the Bodnar GPSDO.

**Step 6.** Attach the GPS 'puck' antenna to the GPS Ant port on the WS8. Place the puck in a window, or outdoors, in a location with a clear view of the sky.

**Step 7.** Using the supplied SMA-M to SO239 adapter cable, attach an 80–10 meter antenna to the ANT port of the FC.

The next steps will make the computer connections. Note that the system is designed to run 'headless': no keyboard, no mouse, no monitor. They can be added if desired, but you will be able to remotely control the WS8 through the RPi (see [Before Proceeding](#before-proceeding) above).

**Step 8.** Connect the Bodnar GPSDO to one of the USB ports on the Raspberry Pi (it does not matter which one).

**Step 9A.** Connect the Raspberry Pi to your local area network (to a router) using an Ethernet cable.

**Step 9B.** Plug the Raspberry Pi power supply into the micro USB jack, then connect the wall wart to power. Wait at least 2 minutes for the Pi to boot up (the green LED, barely visible inside the Pi case, will stop blinking and mostly be off when the boot process completes).

**Step 10.** Note the white LEDs on the GPSDO. At first, they will be blinking as the unit searches for a 'lock' to the GNSS constellations. Once it locks, the LEDs will be on, steady, not blinking. It might take 2, 5, or even 8 minutes to achieve a lock, depending on the placement of the GPS antenna, the quality of the received signals, etc.

**Step 11.** Power up the WS8. Note that one connection has NOT been made yet: the WS8 USB connection will be connected last, after it has been confirmed that you can access the RPi desktop via MeshCentral. The WS8 STATUS LED will blink red until the GPSDO locks. After that, it should be blinking green until it begins transmitting, then flashing blue.

## MeshCentral

MeshCentral is the remote device manager that allows individual WS8 hosts to access their own WS8, while also allowing project administrators to access the entire fleet of WS8s. MeshCentral allows access ONLY to the Raspberry Pis supplied by HamSCI. There is no way for administrators or hosts to access other devices on your local area network.

**Step 12.** Open a Web browser window.

**Step 13.** Go to [meshcentral.hamsci.org](https://meshcentral.hamsci.org) and log in with your credentials. You should see MeshCentral's HamSCI desktop, with an icon for your WS-00X, with status = Powered.

**Step 14.** Click on your WS-00X icon. You should see a new screen having multiple tabs across the top: General, Desktop, Terminal, and more.

**Step 15.** Choose the Desktop tab. You should see a large, black screen labeled Desktop.

**Step 16.** Click on Connect. After a few seconds, you should see a Raspberry Pi desktop.

## Accessing the WSPRSonde via the Raspberry Pi

**Step 17.** Connect the Raspberry Pi to the WS with the supplied USB cable. In a few seconds, you should see either a Remote Disk icon or a dialog box asking what to do with the just attached storage device. Note that the WS is cleverly designed to mimic a USB memory stick on its host computer. (If neither appears, pull out the USB cable, count to ten, re-insert.)

Once you see the Remote Disk, you can open it, and you will see `CONFIG.txt`. It will contain your callsign, bands/frequencies, and various other parameters. All should have been set by HamSCI before shipping the WS. You can of course open the file to view its contents, but do not modify it without consulting HamSCI. Close without saving.

## Congratulations: Your WSPRSonde Should Now Be Transmitting Regularly on Eight Bands

The WS8 Status LED should now be blue, flashing. You may wish to visit [wsprnet.org](https://wsprnet.org) and search for transmissions under your callsign. You should also familiarize yourself with the Turn Island Systems WSPRSonde User Manual, which can be found on their website, <https://turnislandsystems.com>. It is usually stored under the Downloads menu.

You may wish to become familiar with the `STATUS` command. At the time of writing, these are the possible `STATUS` commands via the RPi's Terminal window (example: `STATUS 10`):

| Command | Report |
|---|---|
| `STATUS ALL` | Show all status reports |
| `STATUS 0` | Channel status |
| `STATUS 1` | Channel schedules |
| `STATUS 2` | Current and Voltage monitors |
| `STATUS 3` | Channel frequencies |
| `STATUS 4` | Channel Frequency-Hop settings |
| `STATUS 5` | Channel synthesizer settings ("Tone 0" frequency shown) |
| `STATUS 6` | Reference Clock and GPS status |
| `STATUS 7` | Fault condition report |
| `STATUS 8` | Time display (hh:mm:ss) |
| `STATUS 9` | Callsign, Grid, Power |
| `STATUS 10` | About this WS-8 |
| `STATUS 11` | List of LED status states |
| `STATUS 12` | List of board parameters and monitor conditions in csv format |
| `STATUS 13` | Channel ON/OFF settings |
| `STATUS 14` | Transmit power setting |
| `STATUS 15` | Watchdog timeout setting |
| `STATUS 16` | Reference clock slip count |
| `STATUS 17` | cron list |

## Important Shutdown Details

One of the main reasons hosts are provided with remote access is the ability to shut down the WS8 transmitters via MeshCentral and the RPi Terminal window. The `OFF` command is used:

| Command | Effect |
|---|---|
| `OFF ALL` | Disables all channels |

## Support

HamSCI is committed to supporting system hosts through the system lifetime. All hosts are strongly encouraged to join the HamSCI Google Group and post questions, observations and suggestions there. You should receive a quick reply, and by building a conversation thread, you will help others who may search the postings. Join at <https://groups.google.com/g/hamsci>.

## Awards, Collaborators, Supporters

U.S. National Science Foundation AGS-2432821, Collaborative Research: DASI Track 2: Deployment and Operations of the Ham Radio Science Citizen Investigation (HamSCI) Personal Space Weather Station

The HamSCI Community is led by The University of Scranton Department of Physics and Engineering W3USR, in collaboration with Case Western Reserve University W8EDU, the University of Alabama, the New Jersey Institute of Technology Center for Solar Terrestrial Physics K2MFF, Space Science Institute, Dartmouth College, the MIT Haystack Observatory, TAPR, additional collaborating universities and institutions, and volunteer members of the amateur radio and citizen science communities. We are grateful for the financial support of the United States National Science Foundation, NASA, and Amateur Radio Digital Communications (ARDC).

## Version

This is version 0.1 of the document. It was created by Gary Mikitin with formatting assistance from Claude Opus 5.5, and reviewed by Gary Mikitin afterwards.
