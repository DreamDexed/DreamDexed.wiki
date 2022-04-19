![](https://user-images.githubusercontent.com/2480569/164023830-ebe5b3d2-2263-4dc0-a9b5-bcdf5c13f80a.png)

# Audio

The headphone jack on the Raspberry Pi is known to produce very low quality, noisy sound. Hence it is suitable for functional testing at best. For everything else, you need to either use an i2c DAC or HDMI audio.

## i2c DAC

The [GY PCM5102 DAC module](https://github.com/dwhinham/mt32-pi/wiki/GY-PCM5102-DAC-module) and the [CJMCU 5102 DAC module](https://github.com/dwhinham/mt32-pi/wiki/CJMCU-5102-DAC-module) seem to be reasonably priced i2c DAC modules.

HifiBerry DACs seem to use the same chips but are much higher priced.

## HDMI to audio

As an inexpensive, solder-free alternative you can use a HDMI to VGA adapter with audio out.

![Unbenannt](https://user-images.githubusercontent.com/2480569/163554922-de46c194-2692-4035-bf02-219c9fbdd51c.jpg)

For it to work, you need to [simulate a VGA screen](https://www.geeks3d.com/20091230/vga-hack-how-to-make-a-vga-dummy-plug/) being attached by using a resistor, because otherwise the sound will be silent.

![Unbenannt](https://user-images.githubusercontent.com/2480569/163554234-0b4bf0be-c89f-40be-888a-848b203cd53b.jpg)

Tested on a Raspberry Pi 2 (works), did not get it to work on a Raspberry Pi Zero (yet).