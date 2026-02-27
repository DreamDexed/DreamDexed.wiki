## Mirage Performance Bank (004)

You'll find a lot of really cool new performances in Mirage Bank 004 that use the new effects.

## Audio Signal Path  

The **DreamDexed** significantly extends the classic **MiniDexed** audio architecture. It introduces a **per-TG 3-band EQ** and a **per-TG compressor** for detailed sound sculpting on each channel. Crucially, the simple, fixed master effects are replaced by **three assignable Master FX Slots** and **two independent Send FX Busses (FX1 and FX2)**, each with its own three-slot effect chain.

This provides much greater control over the sound, both on the individual **Tone Generator (TG)** level and at the master bus.  

**MiniDexed Signal Path**
```
MiniDexed  
   ├─ TG1 → Compressor → Pan → Master       ┐   
                             → Reverb-Send  ┤ 
   ...
   └─ TG8 → Compressor → Pan → Master       ┤
                             → Reverb-Send  ┤
                                            ↓  
                                         Mixdown of all TGs and Reverb return
                                            ↓  
                                         Master-Volume
                                            ↓  
                                         Stereo-Out
```

**DreamDexed Signal Path**
```
DreamDexed  
   ├─ TG1 → EQ → Compressor → Pan → Master    ┐
                               ├─ → FX1-Send  ┤
                               ├─ → FX2-Send  ┤
   ...
   └─ TG8 → EQ → Compressor → Pan → Master    ┤
                               ├─ → FX1-Send  ┤
                               ├─ → FX2-Send  ┤
                               └─ → Dry Level ┤
                                              ↓  
                                           Mixdown of all TGs and FX Returns
                                              ↓  
                                           MasterFX-Slot1 → MasterFX-Slot2 → MasterFX-Slot3
                                              ↓  
                                           Master-Volume                                              
                                              ↓
                                           Stereo-Out

FX Bus Chains:
    FX1 Send → FX1-Slot1 → FX1-Slot2 → FX1-Slot3 → FX1-Return (fed back into Mixdown)
    FX2 Send → FX2-Slot1 → FX2-Slot2 → FX2-Slot3 → FX2-Return (fed back into Mixdown)
    Dry Level
The Dry Level controls the volume of the summed, unprocessed TG signal running parallel to the Send Effects.
```

## Flexible Effect Routing (SendFX and MasterFX)

DreamDexed introduces a flexible effects architecture based on assignable slots, available for both the Master Bus and the two independent Send FX Busses (FX1 and FX2).

**Effect Slots**

Additionally, each Send FX bus (FX1 and FX2) also features three serial slots (FXn-Slot1/2/3).
The Master Bus features three slots for serial effects (MasterFX-Slot1/2/3), allowing you to define a custom effect chain for the final stereo output.

**Available Effect Types**

Any effect slot (Send or Master) can be loaded with one of the following effect types, enabling complex signal chains:

- **None:** No effect is applied (bypasses the slot).
- **ZynDistortion:** A versatile waveshaping and distortion effect based on the distortion module of the ZynAddSubFX synthesizer.
- **YKChorus:** A digital recreation of the classic Roland Juno-60 Chorus (see DreamDexed Chorus section for parameters).
- **ZynChorus:** A highly advanced modulation effect based on the ZynAddSubFX engine.
- **ZynSympathetic:** A sympathetic resonance effect derived from the ZynAddSubFX engine.
- **ZynAPhaser:** An "Analog" style Phaser effect derived from the ZynAddSubFX engine.
- **ZynPhaser:** A Phaser effect derived from the ZynAddSubFX engine.
- **DreamDelay:** A versatile Stereo Delay effect (see DreamDexed Delay section for parameters).
- **plateReverb:** The original, resource-efficient Plate Reverb from the MiniDexed.
- **CloudSeed2:** A powerful, high-quality Algorithmic Reverb for lush, dense textures.
- **Compressor:** A fully editable Compressor (identical to the per-TG unit).
- **EQ:** A fully editable 3-band Equalizer (identical to the per-TG unit).

---

## DreamDexed ZynDistortion
The **ZynDistortion** is a versatile waveshaping and distortion effect based on the distortion module of the ZynAddSubFX synthesizer. It is excellent for adding grit, analog warmth, or aggressive destruction to the sound. The effect offers detailed control over the distortion character as well as integrated filtering to tame the harmonic content.

**Parameters**

- **Preset**
  - Selects predefined distortion characteristics (e.g., Overdrive 1, Guitar Amp, etc.) as a starting point.

- **Mix**
  - Range: **100:0 Dry – 0:100 Wet**
  - Controls the balance between the clean and the distorted signal.

- **Panning**
  - Range: **0 – 127 (L – R)**
  - Sets the position of the distorted signal in the stereo field (63/64 = Center).

- **Drive**
  - Range: **0 – 127**
  - Input gain. Higher values result in stronger saturation and more aggressive distortion.

- **Level**
  - Range: **0 – 127**
  - Controls the output volume of the effect. Crucial for balancing levels, as distortion often drastically increases volume.

- **Type**
  - Selects the underlying distortion algorithm (e.g., Soft Knee, Hard Knee, Sine Shaper, etc.).

- **Negate**
  - Values: **0 / 1 (Off / On)**
  - Inverts parts of the waveform or phase, often resulting in a hollow or more digital sound character.

- **Filtering**
  - Values: **0 / 1 (Off / On)**
  - Enables the integrated Lowcut and Highcut filters to shape the frequency response before/after distortion.
  - Lowcut / Highcut
  - Range: **20Hz - 20kHz**
  - Removes bass (Lowcut) or treble (Highcut) frequencies.
Tip: A Highcut is often necessary to remove harsh, digital high frequencies when using strong distortion.

- **Stereo**
  - Values: **0 / 1 (Mono / Stereo)**
  - Toggles between mono and stereo processing.

- **LRCross** (Left/Right Cross)
  - Range: **0 – 127**
Controls the crosstalk between left and right channels. Can be used to widen the stereo image or, at extreme values, invert/narrow it.

- **Shape**
  - Range: **0 – 127**
Adjusts the curve of the waveshaper. Changes the character from subtle saturation to drastic waveform bending.
- **Offset**
  - Range: **0 – 127**
Adds asymmetry to the distortion (simulating DC offset). This generates even harmonics and often produces a "warmer" or "tube-like" tone.

**Practical Uses**

- **Warm Saturation:** Use low Drive and Shape settings to add analog warmth to pads or E-Pianos.
- **Aggressive Leads:** High Drive and specific Type selection for cutting solo sounds.
- **Lo-Fi Textures:** Use Highcut and Filtering to reduce bandwidth and simulate vintage gear.
- **Stereo Width:** Adjust LRCross while in Stereo mode to create wide, distorted walls of sound.

---

## DreamDexed YKChorus

The DreamDexed includes the **YKChorus** effect, modeled after the legendary **Roland Juno-60 Chorus**. This effect is available as a selection in any of the Master or Send FX slots. It adds width, depth, and a lush modulation to the sound by slightly detuning and delaying the signal against itself.
Just like the original hardware, the DreamDexed Chorus is intentionally kept simple: there are only two chorus variants, and both can be enabled at the same time for a richer effect.

**Parameters**
  
- **YKChorusMix**
  - Range: **100:0 Dry – 0:100 Wet**
  - Controls the balance between dry (unprocessed) and wet (delayed) signal.

- **ChorusEnable1**  
  - Values: **On / Off**  
  - Enables the first chorus mode.  

- **ChorusEnable2**  
  - Values: **On / Off**  
  - Enables the second chorus mode.  

- **ChorusLFORate1**  
  - Range: **0 – 100**  
  - Controls the modulation speed (LFO rate) of Chorus 1.  

- **ChorusLFORate2**  
  - Range: **0 – 100**  
  - Controls the modulation speed (LFO rate) of Chorus 2.

**Practical Uses**  

- **Classic Juno Sound:** Enable Chorus 1 or 2 for lush, wide pads.  
- **Dual Mode Richness:** Activate both modes simultaneously for the iconic Juno-60 dual chorus character.  
- **Subtle Width:** Use a single mode with a slower LFO rate for gentle stereo widening.  
- **Dramatic Modulation:** Increase one or both LFO rates for a more animated and extreme effect.  

**Example Setup: Warm Pad Chorus**  

- **Mix Dry:Wet:** 100:40
- **ChorusEnable1:** On  
- **ChorusEnable2:** Off  
- **ChorusLFORate1:** 50  
- **ChorusLFORate2:** (unused)  

**Result:**  
Adds a smooth, wide chorus to pads or strings, reminiscent of the original Juno-60 character.  

---

## DreamDexed ZynChorus

The **ZynChorus** is a highly advanced modulation effect based on the ZynAddSubFX engine. Unlike the simpler *YKChorus*, the ZynChorus offers deep control over the modulation behavior. It is capable of producing everything from subtle thickening to heavy flanging and wide stereo widening effects.

Key features include an adjustable **Feedback** loop (allowing for Flanger/Phaser-like tones) and **LFO Randomness** for simulating the instability of vintage analog gear.

**Parameters**

- **Preset**
  - Selects from various predefined chorus configurations as a starting point.

- **Mix**
  - Range: **100:0 Dry – 0:100 Wet**
  - Controls the balance between the unprocessed and the modulated signal.

- **Panning**
  - Range: **0 – 127** (L – R)
  - Sets the stereo position of the effect output.

- **LFOFreq**
  - Range: **0 – 127**
  - Controls the speed of the modulation (Low Frequency Oscillator).

- **LFORandomness**
  - Range: **0 – 127**
  - Adds unpredictability to the LFO speed.
  - *Use case:* Increase this value to simulate "wobbly" tape effects or aging analog circuits.

- **LFOType**
  - Selects the waveform shape of the LFO (e.g., Triangle, Sine) determining how the pitch modulates up and down.

- **LFOLRDelay (L/R Phase Shift)**
  - Range: **0 – 127**
  - Offsets the LFO modulation between the Left and Right channels.
  - *Result:* High values create a wide, swirling stereo image because the pitch rises in one ear while falling in the other.

- **Depth**
  - Range: **0 – 127**
  - Controls the intensity of the pitch modulation.

- **Delay**
  - Range: **0 – 127**
  - Sets the base delay time between the dry signal and the modulated copy.
  - *Short delay:* Flanger capability.
  - *Long delay:* Thick, doubling chorus.

- **Feedback**
  - Range: **0 – 127**
  - Feeds the modulated signal back into the input.
  - *Crucial:* Set to 0 for a standard Chorus. Increase values to create metallic, swooshing **Flanger** effects.

- **LRCross**
  - Range: **0 – 127**
  - Controls stereo crosstalk. Higher values blend the left and right signals, which can enhance or focus the stereo image depending on the phase.

- **Mode**
  - Values: **Default**, **Flange** (very short delays), **Dual** ( 180° dual phase ensemble chorus ), **Triple** ( 120° triple phase ensemble chorus )
  - Switches between different internal chorus algorithms

- **Subtractive**
  - Values: **Off / On**
  - Inverts the phase of the wet signal. When mixed with the dry signal, this cancels out frequencies, creating a hollower, phasey sound character.

---
## DreamDexed ZynSympathetic

The **ZynSympathetic** is a sympathetic resonance effect derived from the ZynAddSubFX engine. Unlike standard reverbs or delays, it simulates the acoustic phenomenon where passive strings or body resonances vibrate in sympathy with played notes. This adds organic depth, "air," and harmonic body to the sound, making digital FM tones feel much more physical and realistic (e.g., simulating the open strings of a guitar or the cabinet resonance of a piano).

**Parameters**

- **Preset**
  - Selects from predefined resonance configurations tailored for specific instrument types.
  - *Options:* Generic, Piano 12-String, Piano 60-String, Guitar 6-String, Guitar 12-String, Violin, Double Bass.

- **Mix**
  - Range: **100:0 Dry – 0:100 Wet**
  - Controls the balance between the direct signal and the generated sympathetic resonance.

- **Panning**
  - Range: **0 – 127** (L – R)
  - Sets the stereo position of the resonance effect.

- **Q**
  - Range: **0 – 127**
  - Controls the "quality" or sharpness of the resonance.
  - *Low values:* Subtle, woody body.
  - *High values:* Long ringing, metallic tones with distinct pitch.

- **Q Sustain**
  - Range: **0 – 127**
  - Controls the "quality" or sharpness of the resonance.
  - Simulates a piano damper pedal; all strings resonate freely while the pedal is held.

- **Drive**
  - Range: **0 – 127**
  - Increases the input gain into the resonator, adding saturation and harmonics to the sympathetic signal.

- **Level**
  - Range: **0 – 127**
  - Adjusts the overall output volume of the resonance effect before mixing.

- **Type**
  - Values: **Generic, Piano, Guitar**
  - Switches the underlying algorithm model to mimic the specific resonance characteristics of different acoustic bodies.

- **UnisonSize**
  - Range: **1 – 3**
  - Adds multiple detuned copies of the resonance.
  - *Result:* Thickens the sound, similar to a chorus effect applied only to the resonance.

- **UnisonSpread**
  - Range: **0 – 127**
  - Controls the stereo width of the unison detuning.

- **Strings**
  - Range: **0 – 76**
  - Determines the number of simulated sympathetic strings (resonators).
  - *Result:* Higher values create a denser, more complex harmonic texture.

- **Interval**
  - Range: **0 – 127**
  - Controls the tuning spacing (semitones) between the simulated strings relative to the Base Note.

- **BaseNote**
  - Range: **0 – 127** (MIDI Note)
  - Sets the fundamental root note for the resonance simulation.

- **Lowcut**
  - Range: **0 – 127**
  - Removes low frequencies from the resonance to prevent muddiness in the bass range.

- **Highcut**
  - Range: **0 – 127**
  - Dampens high frequencies to create a warmer, darker resonance.

- **Negate**
  - Values: **0 / 1** (Off / On)
  - Inverts the phase of the effect signal. Can change the tonal character when mixed with the dry signal due to phase cancellation.

---

## DreamDexed ZynAPhaser

The **ZynAPhaser** is an "Analog" style Phaser effect derived from the ZynAddSubFX engine. Unlike simple digital phasers, this effect is designed to model the imperfections and character of vintage hardware. It includes specific controls to simulate component variances (**Mismatch**) and internal saturation (**Distortion**), making it perfect for organic, sweeping textures.

**Parameters**

- **Preset**
  - Selects from various predefined phaser configurations.

- **Mix**
  - Range: **100:0 Dry – 0:100 Wet**
  - Controls the balance between the unprocessed and the phased signal.

- **Panning**
  - Range: **0 – 127** (L – R)
  - Sets the stereo position of the effect output.

- **LFOFreq**
  - Range: **0 – 127**
  - Controls the speed of the phasing sweep.

- **LFORandomness**
  - Range: **0 – 127**
  - Adds irregularities to the LFO speed for a less static, more organic sweep.

- **LFOType**
  - Selects the waveform shape of the modulation (e.g., Triangle, Sine).

- **LFOLRDelay**
  - Range: **0 – 127**
  - Offsets the LFO phase between Left and Right channels.
  - *Result:* Creates a wide stereo sweep where the left and right channels are modulated at different times.

- **Depth**
  - Range: **0 – 127**
  - Controls how wide the frequency sweep moves up and down the spectrum.

- **Feedback**
  - Range: **0 – 127**
  - Controls the resonance of the phaser. High feedback creates sharp, singing peaks (whistling effect).

- **Stages**
  - Value: **Integer (e.g., 2, 4, 6, 8, ...)**
  - Determines the number of phase-shifting stages (poles).
  - *4 Stages:* Classic, smooth phasing (similar to vintage pedals like the Phase 90).
  - *12+ Stages:* Complex, vocal-like filtering.

- **LRCross**
  - Range: **0 – 127**
  - Controls stereo crosstalk to blend or widen the image.

- **Subtractive**
  - Values: **0 / 1** (Off / On)
  - Inverts the phase relationship. Instead of peaks, it creates notches in the frequency spectrum, resulting in a hollower sound.

- **Width**
  - Range: **0 – 127**
  - Determines the frequency spread between the individual phase stages.
  - *Low:* Stages are clumped together. *High:* Stages are spread wide across the spectrum.

- **Distortion**
  - Range: **0 – 127**
  - Adds saturation *within* the phaser loop. This mimics the grit of analog circuits when driven hard.

- **Mismatch**
  - Range: **0 – 127**
  - Simulates component tolerances in analog hardware by unevenly spacing the phase stages.
  - *Result:* Adds a "human" or "vintage" imperfection to the sound.

- **Hyper**
  - Values: **0 / 1** (Off / On)
  - Activates "Hyper" mode, which usually increases the intensity and density of the phasing effect.

**Practical Uses**

- **Classic Sweep:** Use **4 Stages**, moderate **Feedback**, and slow **LFOFreq** for the iconic 70s string machine sound.
- **Gritty Texture:** Increase **Distortion** and **Mismatch** to make clean digital sounds feel old and dusty.
- **Stereo Motion:** High **LFOLRDelay** creates a disorienting, swirling stereo effect.

---

## DreamDexed Delay  

The **DreamDexed** features a built-in **stereo delay effect** that can be used to add depth, space, and rhythmic echoes to the sound. The delay is applied after the mixdown stage, affecting the overall stereo output.  

**Parameters ** 

- **DelayMix**  
  - Range: **100:0 Off – 0:100 Wet**  
  - Controls the balance between dry (unprocessed) and wet (delayed) signal.  

- **DelayMode**  
  - Values: **Dual, Crossover, PingPong**  
  - Defines the operating mode of the delay.  

- **DelayTimeL**  
  - Range: **0 – 1000 ms** or **1/1 – 1/32T (tempo-synced)**  
  - Sets the delay time for the **left channel**.  

- **DelayTimeR**  
  - Range: **0 – 1000 ms** or **1/1 – 1/32T (tempo-synced)**  
  - Sets the delay time for the **right channel**.  

- **DelayTempo**  
  - Range: **30 – 240 BPM**  
  - Synchronizes the delay time to tempo (if enabled).  

- **DelayFeedback**  
  - Range: **0 – 100**  
  - Determines how much of the delayed signal is fed back into the input.  
  - Higher values create repeating echoes; extreme settings can create self-oscillation.  

- **DelayHighCut**  
  - Range: **20 Hz – 20.0 kHz**  
  - Simulates an analog-style delay by reducing high frequencies in the echoes.  
  - Lower values = darker repeats.  

**Practical Uses**  

- **Stereo Echoes:** Different left/right times create a wide stereo image.  
- **Ping-Pong Delay:** Echoes bounce between left and right channels for rhythmic movement.  
- **Tempo-Synced Rhythms:** Keep echoes locked to the project tempo for tight grooves.  
- **Analog/Tape Feel:** Combine high feedback with a lower high-cut for warm, dark echoes.  

**Example Setup: Stereo Ping-Pong Delay**  

- **DelayMix:** 100:100 
- **DelayMode:** PingPong  
- **DelayTimeL:** 1/4  
- **DelayTimeR:** 1/8T  
- **DelayTempo:** 120 BPM  
- **DelayFeedback:** 45  
- **DelayHighCut:** 6.0 kHz  

**Result:**  
The signal bounces alternately left and right in sync with the tempo. Echoes gradually darken, creating a warm spatial effect that enhances leads and arpeggios without cluttering the mix.  

**Practical Uses**  

- **Stereo Echoes:** Create wide stereo effects by setting different left and right delay times.  
- **Tempo-Synced Rhythms:** Lock the delay to tempo for tight rhythmic repeats.  
- **Analog Feel:** Use high feedback with a lower high-cut for warm, tape-style echo effects.  

---
## DreamDexed CloudSeed2 Reverb

The **CloudSeed2 Reverb** is a powerful, high-quality **Algorithmic Reverb** effect available as a selection in any of the Master or Send FX slots. It is designed to create lush, dense, and evolving spatial textures, ranging from realistic halls to vast, complex ambient soundscapes. Its architecture includes highly customizable Input Filters, Multitap Delay, Early and Late Diffusion stages, and advanced decay shaping via dedicated EQs.

---

### CloudSeed2 Main Parameters

The top-level menu focuses on the core mix and feedback controls.

| Parameter | Description |
| :--- | :--- |
| **Load Preset** | Allows loading saved presets to quickly set up complex reverb spaces. |
| **Dry Out** | Controls the level of the unprocessed (dry) signal. |
| **Early Out** | Sets the output level of the early reflections (initial room response). |
| **Late Out** | Sets the output level of the late reflections (main reverb decay). |
| **Early FB** | Controls the feedback level within the early diffusion stage. |
| **Late FB** | Controls the feedback level within the late diffusion stage. |
| **Tap Decay** | Adjusts the decay rate of the integrated multitap delay. |
| **Late Decay** | Controls the overall decay time of the late reverb lines. |
| **Late Lines** | Sets the number of late reverberation lines used in the algorithm (Contributes to density). |
| **Bypass** | Toggles the effect On/Off. |

---

### CloudSeed2 Sub-Menus (Advanced Controls)

The CloudSeed2 effect provides dedicated sub-menus for detailed control over various internal stages:

#### 1. Input

Controls how the input signal is prepared before entering the main reverb engine.

| Parameter | Description |
| :--- | :--- |
| **Interpolation** | Sets the quality of delay line interpolation (Higher quality uses more CPU). |
| **L/R Input Mix** | Balances the mix between the left and right input channels feeding the reverb. |
| **High Cut Enabled** | Enables a high-cut filter on the input signal. |
| **High Cut** | Sets the frequency of the input high-cut filter. |
| **Low Cut Enabled** | Enables a low-cut filter on the input signal. |
| **Low Cut** | Sets the frequency of the input low-cut filter. |

#### 2. Multitap Delay

A configurable delay before the early reflections begin, useful for simulating large spaces or creating rhythmic echoes within the reverb tail.

| Parameter | Description |
| :--- | :--- |
| **Enabled** | Toggles the multitap delay On/Off. |
| **Count** | Sets the number of taps used. |
| **Decay** | Controls the decay rate of the taps. |
| **Predelay** | Sets the initial delay time before the first tap. |
| **Length** | Sets the maximum length/span of the multitap delay. |

#### 3. Early Diffusion & Late Diffusion

These modules control the initial scattering (Early) and subsequent build-up (Late) of the sound field, crucial for defining the reverb's character and density.

| Parameter | Description |
| :--- | :--- |
| **Enabled** | Toggles the diffusion stage On/Off. |
| **Stage Count** | Sets the number of diffusion stages (higher count = denser sound). |
| **Delay** | Sets the base delay time for the diffusion stages. |
| **Feedback** | Controls the regeneration within the diffusion stage. |
| **Mod Amount** | Sets the depth of modulation applied to the diffusion delays. |
| **Mod Rate** | Sets the speed of modulation. |

#### 4. Late Lines

Provides specific control over the delay lines that constitute the main decaying reverb tail.

| Parameter | Description |
| :--- | :--- |
| **Mode** | Selects the operational mode for the late lines. |
| **Count** | Sets the number of late lines (affects density and CPU usage). |
| **Size** | Adjusts the perceived size of the reverberant space. |
| **Decay** | Controls the length of the decay time for the late lines. |
| **Mod Amt** | Sets the depth of modulation applied to the late lines. |
| **Mod Rate** | Sets the speed of modulation. |

#### 5. EQ (Low Shelf, High Shelf, Low Pass)

Dedicated equalizers are embedded within the reverb feedback path to shape the decay over time (e.g., to create a darker, warmer, or brighter tail).

| Menu | Parameter | Description |
| :--- | :--- | :--- |
| **Low Shelf** | **Enable** | Toggles the low shelf EQ On/Off. |
| | **Freq** | Sets the corner frequency for the low shelf. |
| | **Gain** | Boosts or cuts low frequencies in the reverb tail. |
| **High Shelf** | **Enable** | Toggles the high shelf EQ On/Off. |
| | **Freq** | Sets the corner frequency for the high shelf. |
| | **Gain** | Boosts or cuts high frequencies in the reverb tail. |
| **Low Pass** | **Enable** | Toggles the low pass filter On/Off. |
| | **Cutoff** | Sets the cutoff frequency of the low pass filter (for darkening the sound). |

---
## DreamDexed EQ  

The **DreamDexed** includes a flexible **3-band equalizer** that can be edited individually for each **Tone Generator (TG)**. An EQ (equalizer) allows you to boost or cut specific frequency ranges in order to shape the tonal balance of a sound.  

The following parameters are available in the TG menu:  

```ruby
EQ Low (-24 dB - +24 dB)
EQ Mid (-24 dB - +24 dB)
EQ High (-24 dB - +24 dB)
EQ Gain (-24 dB - +24 dB)
EQ Low-Mid Freq (20 Hz - 4 kHz) 
EQ Mid-High Freq (500 Hz - 18 kHz)
EQ Pre Lowcut (20 Hz - 20 kHz)
EQ Pre Highcut (20 Hz - 20 kHz)
```

- **EQ Low**  
  - Range: **–24 dB … +24 dB**  
  - Boosts or cuts the low frequencies (bass).  

- **EQ Mid**  
  - Range: **–24 dB … +24 dB**  
  - Boosts or cuts the mid frequencies (body of the sound).  

- **EQ High**  
  - Range: **–24 dB … +24 dB**  
  - Boosts or cuts the high frequencies (clarity, brightness).  

- **EQ Gain**  
  - Range: **–24 dB … +24 dB**  
  - Adjusts the overall output level of the EQ section.  
  - Useful to balance the level after strong boosts or cuts.  

- **EQ Low-Mid Freq**  
  - Range: **20 Hz … 4 kHz**  
  - Sets the center frequency for the **Low/Mid** band.  
  - Example: Set to 80 Hz for deep bass control, or 1 kHz to emphasize lower midrange.  

- **EQ Mid-High Freq**  
  - Range: **500 Hz … 18 kHz**  
  - Sets the center frequency for the **Mid/High** band.  
  - Example: Set to 3 kHz for presence, or 10 kHz for brightness.  

- **EQ Pre Lowcut** - Range: **20 Hz … 20 kHz** - Cuts frequencies **below** the set point (High-Pass Filter).  
  - Useful for removing low-end rumble or sub-bass noise before EQing.  

- **EQ Pre Highcut** - Range: **20 Hz … 20 kHz** - Cuts frequencies **above** the set point (Low-Pass Filter).  
  - Useful for removing digital aliasing or high-frequency noise.

**Practical Uses** - **Clean Up:** Use *Pre Lowcut* around 30–50 Hz to remove inaudible mud and *Pre Highcut* to tame harshness.  
- **Bass Enhancement:** Increase *EQ Low* around 60–120 Hz for a fuller bass sound.  
- **Cutting Mud:** Reduce *EQ Mid* around 200–400 Hz to clean up muddy mixes.  
- **Adding Presence:** Boost *EQ Mid* around 2–4 kHz to make leads cut through the mix.  
- **Smooth Highs:** Adjust *EQ High* around 8–12 kHz for clarity or air.  

**Example Setup: Bright Synth Lead** - **Pre Lowcut:** 40 Hz  
  - **EQ Low:** –3 dB  
- **EQ Mid:** +4 dB  
- **EQ High:** +8 dB  
- **EQ Gain:** 0 dB  
- **Low-Mid Freq:** 1 kHz  
- **Mid-High Freq:** 5 kHz  
- **Pre Highcut:** 18 kHz

**Result:** The lead sound becomes more present and bright, with reduced low-end rumble, enhanced mids for body, and sparkling highs.

---

## DreamDexed Compressor  

The **DreamDexed** includes a built-in **compressor** that can be configured individually for each **Tone Generator (TG)**. A compressor evens out the dynamic range of a signal: louder sounds are reduced in level while quieter sounds can be brought up, resulting in a more balanced and controlled output.  

The following parameters are available in the TG menu: 

```ruby
Compressor Enable (On/Off)
Compressor Pre Gain (-20 dB - +20 dB)
Compressor Threshold (-60 dBFS - 0 dBFS)
Compressor Ratio (1:1 - 20:1)
Compressor Attack Time (0 ms - 1000 ms)
Compressor Release Time (0 ms - 1000 ms)
Compressor Makeup Gain (-20 dB - +20 dB) 
``` 

- **Compressor Enable**  
  - Values: **On / Off**  
  - Activates or deactivates the compressor for the selected TG.  

- **Compressor Pre Gain**  
  - Range: **–20 dB … +20 dB**  
  - Adjusts the input level before compression. Useful to drive the compressor harder or to reduce the signal before processing.  

- **Compressor Threshold**  
  - Range: **–60 dBFS … 0 dBFS**  
  - The level at which compression begins. Signals above this threshold will be reduced.  

- **Compressor Ratio**  
  - Range: **1:1 … 20:1**  
  - Determines how much the signal is reduced once it passes the threshold.  
  - Example: **4:1** means that for every 4 dB above the threshold, only 1 dB will pass through.  

- **Compressor Attack Time**  
  - Range: **0 ms … 1000 ms**  
  - How quickly the compressor reacts once the signal exceeds the threshold.  
  - Short attack = fast response (good for percussive sounds).  
  - Long attack = slower response (preserves more of the initial transient).  

- **Compressor Release Time**  
  - Range: **0 ms … 1000 ms**  
  - How quickly the compressor stops reducing the level after the signal falls below the threshold.  
  - Short release = quick recovery, can sound more “pumpy”.  
  - Long release = smoother but less reactive.  

- **Compressor Makeup Gain**  
  - Range: **–20 dB … +20 dB**  
  - Boosts or attenuates the output after compression.  
  - Used to compensate for the level reduction caused by the compressor.  
 
**Practical Uses**  

- **Taming Dynamics:** Prevent sudden peaks when layering multiple TGs.  
- **Punchy Bass:** Add compression with fast attack and medium release for tighter bass sounds.  
- **Softer Pads:** Use slower attack and longer release to smooth out sustained sounds.  
- **Parallel Style:** Apply heavy compression on one TG and blend with an uncompressed TG for creative textures.  

**Example Setup: Tight Bass Sound**  

- **Enable:** On  
- **Pre Gain:** +6 dB  
- **Threshold:** –20 dBFS  
- **Ratio:** 4:1  
- **Attack:** 10 ms  
- **Release:** 150 ms  
- **Makeup Gain:** +3 dB  

**Result:** The bass sound becomes punchier and more consistent, with reduced peaks and a strong low-end presence. 

## Note Limit + Note Shift

The DreamDexed allows you to define a playable note range for each Tone Generator (TG) directly from the **user interface**. This is especially useful when layering or splitting sounds across the keyboard.

**Limit section has been added to the TG menu and offers three parameters:**

```ruby
Note Limit Limit Low (0 - 127, C-2 - G8)
Note Limit Limit High (0 - 127, C-2 - G8)
Note Limit Shift (-24 - +24)
```

**Note Limit Low**
Range: 0 – 127 (C-2 to G8)
- Sets the lowest MIDI note that the TG will respond to. Notes below this value are ignored.

**Note Limit High**
Range: 0 – 127 (C-2 to G8)
- Sets the highest MIDI note that the TG will respond to. Notes above this value are ignored.

**Note Limit Shift**
Range: –24 … +24 semitones
- Transposes the incoming notes within the defined range up or down in semitone steps.
- Example: If Note Shift is set to +12, all notes are shifted up by one octave.

This feature makes DreamDexed setups more flexible, allowing for complex performance configurations similar to workstation keyboards or multi-timbral synths.

### Special Feature: Note Input via Keyboard 🎹 

The **Note Limit Low** and **Note Limit High** parameters can be set in two ways:  

1. **Standard Input:**  
   - Use the encoder to scroll through the full MIDI note range (0–127, C-2 … G8).  

2. **Direct Note Input (new):**  
   - Press the encoder once → the system will capture the **last note played on the connected keyboard** and assign it directly as the Note Limit value.  

This makes it fast and convenient to set split points or ranges without manually dialing in values. Simply play the desired note on your keyboard and confirm.  

### Example Setup: Bass + Lead Split at C3  

You want to play a **bass sound** with your left hand and a **lead sound** with your right hand on the same keyboard. The split point is **C3**:  

- **TG1 (Bass)**  
  - **Note Limit Low:** 0 (C-2)  
  - **Note Limit High:** 59 (B2)  
  - **Note Shift:** 0  
  - → TG1 will only respond up to **B2**, giving you the bass range.  

- **TG2 (Lead)**  
  - **Note Limit Low:** 60 (C3)  
  - **Note Limit High:** 127 (G8)  
  - **Note Shift:** –12  
  - → TG2 will respond from **C3 upwards**, but shifted **one octave down**.  
  - This way the lead sound doesn’t become too shrill in the high registers.  

```ruby
|<------ TG1: Bass ------>| |<------ TG2: Lead (−12) ------>|
C-2 ...................................................... G8
                    Split Point (C3)
```

---

### MIDI button actions

This feature allows you to use the following acions for MIDI buttons.

 - click
 - doubleclick
 - longpress
 - dec
 - inc

### Example

You can use two MIDI buttons for switching between performances by click or between banks with a long press.

```
MIDIButtonPgmUp=51
MIDIButtonActionPgmUp=click
MIDIButtonPgmDown=52
MIDIButtonActionPgmDown=click
MIDIButtonBankUp=51
MIDIButtonActionBankUp=longpress
MIDIButtonBankDown=52
MIDIButtonActionBankDown=longpress
```

## TG-Link (Tone Generator Parameter Linking)

The **TG-Link** feature allows you to group multiple Tone Generators (TGs) so that editing a parameter on one TG in the group automatically applies the same change to all other TGs in that group. This is **highly useful** for managing layered sounds or parallel setups.

Every TG has a TG-Link parameter in the TG menu.

**Parameter:** TG-Link

- **Default Value:** - (No Link)
- **Possible Values:** A, B, C, D (Assign the TG to one of four link groups)

When you change an editable parameter (e.g., EQ High, Release Time, LFO Depth) on a TG assigned to group A, all other TGs also assigned to group A will receive the identical parameter value.

**Exceptions:** The linking function does not apply to the following parameters, which must be edited individually, even if TGs are linked:
- Pan (Stereo Position)
- Detune (TG Pitch Adjustment)
- TG-Link (The grouping parameter itself)

---

## Status Menu (System Monitoring)

The DreamDexed firmware includes a **Status Menu** for real-time monitoring of critical system parameters, which is particularly useful for verifying performance on various hardware platforms (Raspberry Pi).

Menu Item | Function | Description
-- | -- | --
**CPU Temp** | `ShowCPUTemp` | Displays the current CPU temperature in Celsius (°C) and the configured maximum allowed temperature (e.g., `55/85 C`).
**CPU Speed** | `ShowCPUSpeed` | Displays the current operating CPU frequency in MHz and the configured maximum frequency (e.g., `600/1500 MHz`).
**Net IP** | `ShowIPAddr` | Displays the current IP address (e.g., `192.168.0.22`).
**Version** | `ShowVersion` | Displays the current version (e.g., `260120-c807eef`).

## ST7789 Fonts

A 12x22 sized font has beend added, so LCDColumns=20 and ST7789FontSize=12 can be used on Pirate Audio or other ST7789 displays.

## Noiseless performance change

The volume ramps down/up before/after the performance change.

## USB Boot support

If you don't have an SD card, just copy the files to a FAT formatted USB drive, and boot from there.

## Default screen

To use Performance load as default (startup) screen please add the following to the minidexed.ini:

```
DefaultScreen=1
```

## Fixed pan channel order

```
0.0 full left
1.0 full right
```
---

## Feature: MIDI Rx flags

Per-TG flags for receiving the following MIDI CC-s:

**Path:** Menu > TGn > MIDI

- Sustain Rx
- Portamento Rx
- Sostenuto Rx
- Hold2 Rx

---

## Feature: SysEx Channel and SysEx Enable

Per-TG SysEx Channel and SysEx Enable configuration options

**Path:** Menu > TGn > MIDI

- SysEx Channel
- SysEx Enable

---

## Feature: Performance Design Filter

**Purpose:** This feature simplifies sound design and the creation of performances (layering). Previously, parameter changes via an editor (e.g., Dexed) or MIDI CC commands always affected all Tone Generators (TGs) sharing the same MIDI channel globally. To edit specific TGs or groups, the MIDI channels of the unaffected TGs had to be adjusted beforehand.

**The Design Filter** solves this problem by selectively controlling which TGs are allowed to process incoming SysEx data (from Dexed) and MIDI CC commands (from a controller).

**Path:** Menu > Performance > Design Filter

**Settings:**

- None The filter is inactive. All TGs receive SysEx and CC data as usual (default behavior).

- TG-Link A / B / C / D SysEx and MIDI CC commands are received only by TGs assigned to the selected Link Group (A, B, C, or D). This allows for the simultaneous editing of a specific layer group.

- TG1 – TG8 SysEx and MIDI CC commands are forwarded exclusively to the selected TG (1 to 8). All other TGs ignore the commands, regardless of their MIDI channel.

- Channel 1 – Channel 16 SysEx and MIDI CC commands are received only by TGs configured to the MIDI channel set here.

---

## Feature: Multiple Bus support

Add ToneGenerators=24 (or 32 if Pi5) to the minidexed.ini, then the Bus1 Bus2 Bus3 (Bus4) menus will appear.

For Pi4, it is recommended to use the fast=true option in the [cmdline.txt](https://github.com/rsta2/circle/blob/master/doc/cmdline.txt) .

You can check the CPU speed and temperature in the Status menu. Install a heatsink if necessary. You can adjust the socmaxtemp also.

Please update the Mirage Bank.

BusN > Performance

    Load: Load the first bus of a performance

    Bank: Change the bank

    Type:
        TGs + SendFXs (default)
        TGs
        SendFXs
        SendFX1
        SendFX2
        SendFX1ToFX2
        SendFX2ToFX1
        MasterFX
        Bus + MasterFX

    MIDI Ch: Bus MIDI Channel: 1-16, Omni, Off (TG Channel as in the performance)