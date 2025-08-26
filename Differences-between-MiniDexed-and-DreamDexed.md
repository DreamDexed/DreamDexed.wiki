The DreamDexed has a 3-band EQ and a compressor for each TG, and there is another master EQ and a fully editable master compressor in front of the stereo output.


## Audio signal path of the MiniDexed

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

## Audio signal path of the DreamDexed (so far)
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

The following parameters can be edited for each EQ:

```ruby
EQ Low (-24 dB - +24 dB)
EQ Mid (-24 dB - +24 dB)
EQ High (-24 dB - +24 dB)
EQ Gain (-24 dB - +24 dB)
EQ Low-Mid Freq (20 Hz - 4 kHz) 
EQ Mid-High Freq (500 Hz - 18 kHz)
```

---

## DreamDexed Compressor

The following parameters can be edited for each compressor:

```ruby
Compressor Enable (On/Off)
Compressor Pre Gain (-20 dB - +20 dB)
Compressor Threshold (-60 dBFS - 0 dBFS)
Compressor Ratio (1:1 - 20:1)
Compressor Attack Time (0 ms - 1000 ms)
Compressor Release Time (0 ms - 1000 ms)
Compressor Makeup Gain (-20 dB - +20 dB) 
```
--- 

## Note Limit + Note Shift

The DreamDexed allows you to define a playable note range for each Tone Generator (TG) directly from the user interface. This is especially useful when layering or splitting sounds across the keyboard. The new Note Limit section has been added to the TG menu and offers three parameters:

**Limit section has been added to the TG menu and offers three parameters:**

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

```ruby
Note Limit Limit Low (0 - 127, C-2 - G8)
Note Limit Limit High (0 - 127, C-2 - G8)
Note Limit Shift (-24 - +24)
```

This feature makes DreamDexed setups more flexible, allowing for complex performance configurations similar to workstation keyboards or multi-timbral synths.

## Example Setup: Bass + Lead Split at C3  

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