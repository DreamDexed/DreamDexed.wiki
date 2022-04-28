## minidexed.ini

Content to be written

## cmdline.txt

Some MIDI keyboards need `usbspeed=full` to be set in this file, or else you will get missed MIDI events. Note that when `usbspeed=full` is set, PC keyboards may no longer work.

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