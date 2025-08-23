The DreamDexed has a 3-band EQ and a compressor for each TG, and there is another master EQ and a fully editable master compressor in front of the stereo output.


### Audio signal path of the MiniDexed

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

### Audio signal path of the DreamDexed (so far)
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
### DreamDexed EQ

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

### DreamDexed Compressor

The following parameters can be edited for each compressor:

```ruby
Compressor Enable (On/Off)
Compressor Pre Gain (-20 dB - +20 dB)
Compressor Attack Time (0 ms - 1000 ms)
Compressor Release Time (0 ms - 1000 ms)
Compressor Threshold (-60 dBFS - 0 dBFS)
Compressor Ratio (1:1 - 20:1)
```

### Note Limit + Note Shift

The DreamDexed can now set the keyboard range for each TG via the UI. The Note Limit menu item has been added to the TG menu.
