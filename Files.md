## minidexed.ini

Content to be written

## cmdline.txt

Some MIDI keyboards need `usbspeed=full` to be set in this file, or else you will get missed MIDI events. Note that when `usbspeed=full` is set, PC keyboards may no longer work.

Some MIDI controllers attempt to set up other USB endpoints in addition to the audio/MIDIStreaming endpoint.  In the event log (on the HDMI display) if you see messages such as the following, then try adding `usbignore=int3-0-0`, or whatever the first failing USB interface is for your keyboard.  Don't do this for int1-3-0, that is the MIDI interface, (and also note that the message "function is not supported" is not a failure and can be ignored):
```
usbdev1-1: Interface int3-0-0 found
usbdev1-1: Cannot get HID report descriptor
usbdev1-1: Interface int1-3-0 found
usbdev1-1: Using device/interface int1-3-0
xhciep: Transfer timed out
usbdev1-1: Cannot set configuration (1)
usbhub: Port 1: Cannot configure device
```
This also seems to be the case for home-built MIDI Controllers based on CircuitPython especially if used with MiniDexed on a Raspberry Pi 4 (for details, see https://github.com/probonopd/MiniDexed/discussions/197).  An alternative solution is to disable the HID int3-0-0 interface on the CircuitPython device ([as described in this article](https://learn.adafruit.com/customizing-usb-devices-in-circuitpython?view=all)) by creating a boot.py file that contains the following:
```
# CircuitPython boot.py file
import usb_hid, usb_midi
usb_hid.disable()
usb_midi.enable()
```

## Voice data (`.syx` files)

Voice data (the contents of cartridges) can be put as `.syx` files into the `sysex/voice/` directory on the SD card.  This isn't part of the release, so has to be created separately.

The files have to be numbered and named in this way:

```
sysex/voice/000000_filename.syx
sysex/voice/000001_filename.syx
...
```

The number (000000, 000001) corresponds to the "bank" number (in decimal) used when selecting voices for the tone generators via the menu.  "filename" is used as the name for the voice bank.  Any errors in reading voice data will be printed to an attached display, so if there are voices missing, or no voices at all, check for errors such as "Directory sysex/voice not found", "Invalid filename format" or "Invalid size or format" on startup.

There is a script `getsysex.sh` that can download some `.syx` files and place them into the `sysex/voice` directory with working names for you automatically.