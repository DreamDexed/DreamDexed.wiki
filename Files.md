## minidexed.ini

Content to be written

## cmdline.txt

Some MIDI keyboards need `usbspeed=full` to be set in this file, or else you will get missed MIDI events. Note that when `usbspeed=full` is set, PC keyboards may no longer work.

## Voice data (`.syx` files)

Voice data (the contents of cartridges) can be put as `.syx` files into the `sysex/voice/` directory on the SD card.
The files have to be numbered and named in this way:

```
sysex/voice/000000_filename.syx
sysex/voice/000001_filename.syx
...
```

There is a script `getsysex.sh` that can download some `.syx` files and place them into the `sysex/voice` directory with working names for you automatically.