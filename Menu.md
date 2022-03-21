In order to use menu-driven operation it is possible to attach an alphanumeric 16x2 1602 LCD with HD44780 kompatiblem Chipsatz
[like this](https://www.berrybase.de/en/sensors-modules/displays/alphanumeric-displays/alphanumerisches-lcd-16x2-gr-252-n/gelb) and a rotary encoder [like this](https://www.berrybase.de/en/components/passive-components/potentiometer/rotary-encoder/drehregler/rotary-encoder-mit-breakoutboard-ohne-gewinde-und-mutter) to the Raspberry Pi. This is optional. You can use the instrument without such a display and rotary encoder, but in this case you will need to configure the instrument using MIDI commands and/or configuration files edited on a computer.

Depending on the contents of the file `performance.ini` on your SD card the default settings that are loaded when the instrument is switched on may vary.

This is the menu when you switch on the device:

![image](https://user-images.githubusercontent.com/2480569/159366133-4a47dc2f-6d15-4e49-b40b-0194ee5b152d.png)

To **select another voice**, rotate the knob clockwise:

![image](https://user-images.githubusercontent.com/2480569/159366220-78c4335c-dbea-4f54-86a7-4adcd87b6656.png)

To **select another bank of voices** ("memory card"), click the knob. You will see the currently selected bank:

![image](https://user-images.githubusercontent.com/2480569/159366597-d3ba7030-54cf-432a-a21b-4a907717af11.png)

Rotate the knob clockwise to select another bank. By default, only the built-in default bank `NO NAME` is available. Each bank is a `.syx` file containing a bank of voices.

To **change the volume**, click the knob and then rotate the knob to select the desired volume level:

![image](https://user-images.githubusercontent.com/2480569/159366985-81f9cced-3150-4dfb-a0ab-567022479b22.png)

To **select stereo (right/left) panning**, click the knob and then rotate the knob to select the desired panning:

![image](https://user-images.githubusercontent.com/2480569/159367285-a0f6626b-05dd-4866-83e6-0dd671128ed4.png)

To **detune a voice**, click the knob and then rotate the knob to select the detuning:

![image](https://user-images.githubusercontent.com/2480569/159367533-d1d854a1-79f4-4f1b-be2f-57134fe79403.png)

To **set the MIDI channel**, click the knob and then rotate the knob to select a MIDI channel, or 0 for no MIDI channel, or OMNI if the voice should be played in response to incoming data on any MIDI channel. Note that from the OFF position, you need to rotate the knob counter-clockwise.

![image](https://user-images.githubusercontent.com/2480569/159371038-89919990-ba38-419d-baf8-fbcf38c3dd2c.png)

There are up to 8 tone generators (TG) that can be used simultaneously. To **select another tone generator**, double-click the knob. Note that the display changes from "TG1" to "TG2" and other tone generators if you repeat double-clicking:

![image](https://user-images.githubusercontent.com/2480569/159370734-7bb58795-01c0-4d0c-b5d5-ab479fb8ec92.png)

To **return to the initial screen** (first tone generator), hold the knob pressed until the menu returns to the initial screen:

![image](https://user-images.githubusercontent.com/2480569/159370801-5a04da71-c4f7-450a-8f6d-15a4423472a2.png)

To **restart the device** hold the knob pressed until the device restarts.

Screenshots generated with http://avtanski.net/projects/lcd/.