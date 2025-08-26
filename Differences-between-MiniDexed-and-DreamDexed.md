## Audio Signal Path  

The **DreamDexed** extends the classic **MiniDexed** audio architecture by adding a **per-TG 3-band EQ** and a **per-TG compressor**, as well as a **master EQ** and a **fully editable master compressor** before the stereo output.  

This provides much greater control over the sound, both on the individual **Tone Generator (TG)** level and at the master bus.  

**MiniDexed Signal Path**
```ruby
MiniDexed  
   ├─ TG1 → Pan → Reverb-Send 
   ├─ TG2 → Pan → Reverb-Send
   ├─ TG3 → Pan → Reverb-Send
   ├─ TG4 → Pan → Reverb-Send
   ├─ TG5 → Pan → Reverb-Send 
   ├─ TG6 → Pan → Reverb-Send  
   ├─ TG7 → Pan → Reverb-Send  
   └─ TG8 → Pan → Reverb-Send 
                             ↓  
                            Mixdown of all TGs  
                             ↓  
                            Compressor 
                            (Non-parameterizable-Limiter)
                             ↓  
                            Master-Volume
                             ↓  
                            Stereo-Out
```

**DreamDexed Signal Path**
```ruby
DreamDexed  
   ├─ TG1 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG2 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG3 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG4 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG5 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG6 → Pan → Reverb-Send → EQ → Compressor  
   ├─ TG7 → Pan → Reverb-Send → EQ → Compressor  
   └─ TG8 → Pan → Reverb-Send → EQ → Compressor  
                                               ↓  
                                              Mixdown of all TGs  
                                               ↓  
                                              Master-EQ  
                                               ↓  
                                              Master-Compressor (Limiter)
                                               ↓  
                                              Master-Volume                                              
                                               ↓
                                              Stereo-Out
```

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

---

### Practical Uses  

- **Bass Enhancement:** Increase *EQ Low* around 60–120 Hz for a fuller bass sound.  
- **Cutting Mud:** Reduce *EQ Mid* around 200–400 Hz to clean up muddy mixes.  
- **Adding Presence:** Boost *EQ Mid* around 2–4 kHz to make leads cut through the mix.  
- **Smooth Highs:** Adjust *EQ High* around 8–12 kHz for clarity or air.  

---

### Example Setup: Bright Synth Lead  

- **EQ Low:** –3 dB  
- **EQ Mid:** +4 dB  
- **EQ High:** +8 dB  
- **EQ Gain:** 0 dB  
- **Low-Mid Freq:** 1 kHz  
- **Mid-High Freq:** 5 kHz  

Result: The lead sound becomes more present and bright, with reduced low-end rumble, enhanced mids for body, and sparkling highs.  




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
  - *Fun fact: This is the only “makeup” where you don’t have to wait for your partner to get ready.* 😉  

---

### Practical Uses  

- **Taming Dynamics:** Prevent sudden peaks when layering multiple TGs.  
- **Punchy Bass:** Add compression with fast attack and medium release for tighter bass sounds.  
- **Softer Pads:** Use slower attack and longer release to smooth out sustained sounds.  
- **Parallel Style:** Apply heavy compression on one TG and blend with an uncompressed TG for creative textures.  

---

### Example Setup: Tight Bass Sound  

- **Enable:** On  
- **Pre Gain:** +6 dB  
- **Threshold:** –20 dBFS  
- **Ratio:** 4:1  
- **Attack:** 10 ms  
- **Release:** 150 ms  
- **Makeup Gain:** +3 dB  

Result: The bass sound becomes punchier and more consistent, with reduced peaks and a strong low-end presence. 

--- 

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