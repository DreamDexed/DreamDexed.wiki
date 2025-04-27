Welcome to the MiniDexed wiki!

Select a page from the right-hand side of this page.

![minidexed](https://user-images.githubusercontent.com/2480569/161813414-bb156a1c-efec-44c0-802a-8926412a08e0.jpg)

<!--
![green-minidexed-small](https://user-images.githubusercontent.com/2480569/169109422-3bea5b13-3a31-4f22-9c05-42ade11cafea.jpg)
-->

# MiniDexed - Quick Start Guide

__NOTE:__ This Quick Start Guide assumes a Raspberry Pi 2, Zero 2 or later, with Rotary Encoder and Display. Other hardware configurations are possible.

## First Things First

So you just finished [assembling](Hardware) your MiniDexed?  
Your soldering blisters have been medically treated, sweet sounds are coming from the DAC, and your display and encoder are alive and kicking?

Power up your MiniDexed and set your MIDI keyboard to **MIDI Channel 1**.

The top-level menu displays:

```
TG1 – TG2 – TG3 – TG4 – TG5 – TG6 – TG7 – TG8 – Effects – Master Volume – Performance
```

- **TG** stands for Tone Generator, corresponding to a TF module of a Yamaha TX816 — effectively, each TG represents one instance of Dexed.
- Arrows `< >` on the second display line indicate whether a menu point or a parameter can be accessed by turning the encoder left or right.

## The Mighty Encoder

With the encoder, you control everything:

- **Turn the encoder**: Move sideways through the menu or tweak a parameter.
- **Short press**: Dive one level deeper into the menu.
- **Long press**: Jump one level up.
- **Double-click**: Don't panic — that's the **Home** function! Return to the top-level menu at “TG1”.

## Master Volume

- Rotate the encoder to scroll through the top-level menu until you reach **Master Volume**.
- Press the encoder once to select it.
- The first line of the display will show "Master Volume"; the second line will display a volume bar.
- Rotate the encoder to adjust the output volume.
- Long-press the encoder to return to the previous menu level.

## Performance

### What is a Performance?

A **Performance** saves all settings for the eight Tone Generators:
- Voice
- Volume
- MIDI channel
- Reverb Send
- Pan
- Detune
- And much more!

The provided Performances are configured for **single-player operation**, meaning sounds are layered and split, and accessible via **MIDI Channel 1**.

### Loading a Performance

- At the top-level menu, rotate the encoder to select **Performance**.
- Press the encoder once: the display will show "Performance" and "Load".
- Press the encoder again to access the Performance selection.
- Rotate to select a Performance and press to load it.

🎸 **Keep on rockin’!**

### Performance Banks

- MiniDexed organizes Performances into **Banks**.
- Each Bank can hold up to **128 Performances**.
- In the menu under **Performance → Bank**, you can load different Banks.

## Multitimbral Operation

The Performance "**MultiTimbral**" in **Bank 128_Laboratory** is a perfect starting point if you want to fire different DX7 sounds from a sequencer.

The channel mapping is as follows:

- TG1 → MIDI Channel 1
- TG2 → MIDI Channel 2
- ...
- TG8 → MIDI Channel 8

Settings for each Tone Generator (**TG1–TG8**) can be adjusted individually in their respective menus.

## Menu Overview

An overview of the top two menu levels (there are [many more](Menu)! 😅):

### Top Menu Level
```
<TG1 – TG2 – TG3 – TG4 – TG5 – TG6 – TG7 – TG8 – Effects – Master Volume – Performance>
```

### Second Level under TG1 – TG8
- Voice
- Bank
- Volume
- Pan
- Reverb-Send
- Detune
- Cutoff
- Resonance
- Pitch Bend
- Portamento
- Poly/Mono
- Modulation
- Channel
- Edit Voice

### Second Level under Effects
- Compress 
- Reverb

### Second Level under Master Volume
- Master Volume (with volume bar)

### Second Level under Performance
- Load
- Save
- Delete
- Bank
- PCCH

## A Quick Tip

Want your MiniDexed to **always boot** straight into your favorite sound?  
Maybe a piano? Maybe lush strings?

Here's how:

1. Load the Performance you want.
2. Go to the menu: **Performance → Save → Save as default**.
3. Done! Your MiniDexed will now automatically load your chosen Performance every time you power it on.

## Notes

For everything else, check out the other pages in the MiniDexed wiki.

And if you get stuck or have questions, the 👉 [MiniDexed Discussions](../../discussions) are there to help you.


## Acknowledgment

This miniDexed - Quick Start Guide was written by [__Banana71__](https://github.com/Banana71).