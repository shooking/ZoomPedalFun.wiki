# G5 Sysex Strings

These are the gratuitous "does useful stuff" strings I have found (either found via R&D but all tested on my G5).
They _might_ work on other pedals BUT you would need to swap the model ID (see Universal String below) to stand a chance.
As ever, proceed with caution - you are doing this to your pedal.
I have checked the B1On but I cannot know how you apply these. I take no responsibility - as per the Creative Commons licence.


Function  | Sysex String                     | Returns  | Comments
:-------- | :------------------------------- | :------- | :-------------------------------------------------------------------------
Identify  | f0 7e 00 06 01 f7                | F0 7E 00 06 02 52 **5B** 00 00 00 **31 2E 32 30** F7  | ****Universal String responds with model ID and firmware version
EditorOn  | f0 52 00 5B **50** f7                | | Turn Editor mode on so Zoom pedal spits out some content
EditorOff | f0 52 00 5B **51** f7                | | Turn Editor mode off
Signal Flow | F0 52 00 5B 31 0C 03 00 00 F7      | | Left to right (so FX1 flows into FX2)
Signal Flow | F0 52 00 5B 31 0C 03 01 00 F7      | | Right to left (so FXN flows into FX(N-1))
SelectPatch1 | B0 00 00 B0 20 bn C0 00 | bn is bank number hex 00 - 62. Recall 99 banks of 3 patches | Patch 1 of 3 in a bank
SelectPatch2 | B0 00 00 B0 20 bn C0 01 | | Patch 2 of 3 in a bank
SelectPatch3 | B0 00 00 B0 20 bn C0 02 | | Patch 3 of 3 in a bank
GetCurrentPatch | F0 52 00 5B 29 F7 | F0 52 00 5B 28 ... data ... F7 | Returns current patch in raw format. 164 bytes
GetPatch | F0 52 00 5B 09 00 00 ${hexPatch} F7 | f0 52 00 58 08 ... | Returns given patch (value -1 as hex) in raw format. 174 bytes
FXM_OnOff | F0 52 00 5B 31 (M-1) 00 (00 or 01) 00 F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 8th byte is 0 for off, 1 for on.
FXM_ID | F0 52 00 5B 31 (M-1) 01 xx xx F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 8th byte means FX, If we set next two to 00 we set bypass. BUT you have to move off/on to preset to see it. Not sure of other FXIDs yet.
FXM_PN | F0 52 00 5B 31 ${hexFX} ${hexParam} ${hexValueLow} ${hexValueHigh} F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 7th byte is parameter + 1, bytes 8 & 9 are low and high bytes of Parameter values
Tempo Lowest  | F0 52 00 5B 31 0C 02 28 00 F7 | 40 BPM | lowest tempo
Tempo Highest | F0 52 00 5B 31 0C 02 7A 01 F7 |250 BPM | highest tempo
CTL Switch Dest | F0 52 00 5B 31 09 03 00 00 F7 | | NO ASSIGN
CTL Switch Dest | F0 52 00 5B 31 09 03 01 00 F7 | | FX1
CTL Switch Dest | F0 52 00 5B 31 09 03 02 00 F7 | | FX2 etc
CTL Switch Dest | F0 52 00 5B 31 09 03 0a 00 F7 | | TAP TEMPO
CTL Switch Dest | F0 52 00 5B 31 09 03 0b 00 F7 | | BYPASS/MUTE
CTL Switch Dest | F0 52 00 5B 31 09 04 00 00 F7 | Sometimes a 2nd param| Delay. Hold
CTL Switch Dest | F0 52 00 5B 31 09 04 01 00 F7 | Sometimes a 2nd param| Delay. HoinputMute




# G5 Patches

There are 297 patches that store the (up to) 9 FX, On/Off state.
3 patches per bank - selected via footswitch 1, 2, 3.
Banks are numbered 1 - 99.

Unpacked Patch

Byte index 0 - 138  | name | range            | Comments
:---- | :-------------| :---------------------| :---------------------------------------
0   | FX1 ID | ?? | bit 0 is OnOff state
1   | FX1 P1 | b1 - 7 | value shifted left. Continued in next byte
2   | FX1 P1 | b0 - 4 | check it is 12 bits
12   | FX2 ID | ?? | bit 0 is OnOff state
24   | FX3 ID | ?? | bit 0 is OnOff state
36   | FX4 ID | ?? | bit 0 is OnOff state
48   | FX5 ID | ?? | bit 0 is OnOff state
60   | FX6 ID | ?? | bit 0 is OnOff state
72   | FX7 ID | ?? | bit 0 is OnOff state
84   | FX8 ID | ?? | bit 0 is OnOff state
108   | Patch Volume | 0 - 120 | full byte

# G5 FXM_ID

Sysex String                     | Comments
:------------------------------- | :-------------------------------------------------------------------------
F0 52 00 5B 31 **00** 01 00 00 F7    | FX slot number - 1. So 00 => FX1
F0 52 00 5B 31 00 **01** 00 00 F7    | FX mode
F0 52 00 5B 31 00 01 **00 00** F7    | FX low, high byte for FX ID. Seems different concept to ZDL/ZD2 formats
F0 52 00 5B 31 00 01 00 00 F7    | M-Filter
F0 52 00 5B 31 00 01 01 00 F7    | The Vibe
F0 52 00 5B 31 00 01 02 00 F7    | Z-Organ
F0 52 00 5B 31 00 01 03 00 F7    | Slicer
F0 52 00 5B 31 00 01 04 00 F7    | Phase Dly
F0 52 00 5B 31 00 01 05 00 F7    | Filter Dly
F0 52 00 5B 31 00 01 06 00 F7    | Pitch Delay
F0 52 00 5B 31 00 01 07 00 F7    | Stereo Delay
F0 52 00 5B 31 00 01 08 00 F7    | Bit Crush
F0 52 00 5B 31 00 01 09 00 F7    | Bomber
F0 52 00 5B 31 00 01 0a 00 F7    | Duo-Phase
F0 52 00 5B 31 00 01 0b 00 F7    | MonoSynth
F0 52 00 5B 31 00 01 0c 00 F7    | Seq Filter
F0 52 00 5B 31 00 01 0d 00 F7    | Random Filter
F0 52 00 5B 31 00 01 0e 00 F7    | Warp Filter
F0 52 00 5B 31 00 01 0f 00 F7    | Trigger Hold Delay
F0 52 00 5B 31 00 01 10 00 F7    | Chorus Delay
F0 52 00 5B 31 00 01 11 00 F7    | Cho Rev
F0 52 00 5B 31 00 01 12 00 F7    | Dly+Rev
F0 52 00 5B 31 00 01 13 00 F7    | Comp Phsr
F0 52 00 5B 31 00 01 14 00 F7    | Comp AWah
F0 52 00 5B 31 00 01 15 00 F7    | Flanger V-CHO
F0 52 00 5B 31 00 01 16 00 F7    | Comp OD
F0 52 00 5B 31 00 01 17 00 F7    | Comp
F0 52 00 5B 31 00 01 18 00 F7    | Rack Comp
F0 52 00 5B 31 00 01 19 00 F7    | M Comp
F0 52 00 5B 31 00 01 1a 00 F7    | Slow ATTCK
F0 52 00 5B 31 00 01 1b 00 F7    | ZNR 
F0 52 00 5B 31 00 01 1c 00 F7    | Noise Gate
F0 52 00 5B 31 00 01 1d 00 F7    | DIRTY GATE
F0 52 00 5B 31 00 01 1e 00 F7    | GraphicEQ
F0 52 00 5B 31 00 01 1f 00 F7    | ParaEQ
F0 52 00 5B 31 00 01 20 00 F7    | CombFLTR
F0 52 00 5B 31 00 01 21 00 F7    | AutoWah
F0 52 00 5B 31 00 01 22 00 F7    | Resonance
F0 52 00 5B 31 00 01 23 00 F7    | STEP
F0 52 00 5B 31 00 01 24 00 F7    | CRY
F0 52 00 5B 31 00 01 25 00 F7    | Octave
F0 52 00 5B 31 00 01 26 00 F7    | Tremolo
F0 52 00 5B 31 00 01 27 00 F7    | Phaser
F0 52 00 5B 31 00 01 28 00 F7    | RingMod
F0 52 00 5B 31 00 01 29 00 F7    | CHORUS
F0 52 00 5B 31 00 01 2a 00 F7    | Detune
F0 52 00 5B 31 00 01 2b 00 F7    | VintageCE
F0 52 00 5B 31 00 01 2c 00 F7    | StereoCho
F0 52 00 5B 31 00 01 2d 00 F7    | Ensemble
F0 52 00 5B 31 00 01 2e 00 F7    | VinFLNGR
F0 52 00 5B 31 00 01 2f 00 F7    | DynaFLNGR
F0 52 00 5B 31 00 01 30 00 F7    | Vibrato
F0 52 00 5B 31 00 01 31 00 F7    | PitchSHFT
F0 52 00 5B 31 00 01 32 00 F7    | BendCHO
F0 52 00 5B 31 00 01 33 00 F7    | MonoPitch
F0 52 00 5B 31 00 01 34 00 F7    | HPS
F0 52 00 5B 31 00 01 35 00 F7    | DELAY
F0 52 00 5B 31 00 01 36 00 F7    | TapeEcho
F0 52 00 5B 31 00 01 37 00 F7    | ModDelay
F0 52 00 5B 31 00 01 38 00 F7    | AnalogDLY
F0 52 00 5B 31 00 01 39 00 F7    | ReverseDelay
F0 52 00 5B 31 00 01 3a 00 F7    | Multi Tap Delay
F0 52 00 5B 31 00 01 3b 00 F7    | Dyna Delay
F0 52 00 5B 31 00 01 3c 00 F7    | HALL
F0 52 00 5B 31 00 01 3d 00 F7    | ROOM
F0 52 00 5B 31 00 01 3e 00 F7    | TiledRm
F0 52 00 5B 31 00 01 3f 00 F7    | Spring
F0 52 00 5B 31 00 01 40 00 F7    | Arena Reverb
F0 52 00 5B 31 00 01 41 00 F7    | Early Reflection
F0 52 00 5B 31 00 01 42 00 F7    | AIR
F0 52 00 5B 31 00 01 43 00 F7    | Pedax Vx
F0 52 00 5B 31 00 01 44 00 F7    | Pedal Cry
F0 52 00 5B 31 00 01 45 00 F7    | PDL Pitch
F0 52 00 5B 31 00 01 46 00 F7    | PdlMnPit
F0 52 00 5B 31 00 01 47 00 F7    | Booster
F0 52 00 5B 31 00 01 48 00 F7    | OverDrive
F0 52 00 5B 31 00 01 49 00 F7    | T Scream
F0 52 00 5B 31 00 01 4a 00 F7    | Governor
F0 52 00 5B 31 00 01 4b 00 F7    | Dist+
F0 52 00 5B 31 00 01 4c 00 F7    | Dist 1
F0 52 00 5B 31 00 01 4d 00 F7    | Squeak
F0 52 00 5B 31 00 01 4e 00 F7    | Fuzz Smile
F0 52 00 5B 31 00 01 4f 00 F7    | Great Muff
F0 52 00 5B 31 00 01 50 00 F7    | MetalWRLD
F0 52 00 5B 31 00 01 51 00 F7    | HotBox
F0 52 00 5B 31 00 01 52 00 F7    | Z Wild
F0 52 00 5B 31 00 01 53 00 F7    | Lead
F0 52 00 5B 31 00 01 54 00 F7    | Extreme DISTORTION
F0 52 00 5B 31 00 01 55 00 F7    | Acoustic
F0 52 00 5B 31 00 01 56 00 F7    | Z Clean
F0 52 00 5B 31 00 01 57 00 F7    | Z MP1
F0 52 00 5B 31 00 01 58 00 F7    | Z BOTTOM
F0 52 00 5B 31 00 01 59 00 F7    | Z DREAM
F0 52 00 5B 31 00 01 5a 00 F7    | Z SCREAM
F0 52 00 5B 31 00 01 5b 00 F7    | Z Neos
F0 52 00 5B 31 00 01 5c 00 F7    | FD COMBO
F0 52 00 5B 31 00 01 5d 00 F7    | VX COMBO
F0 52 00 5B 31 00 01 5e 00 F7    | US BLUES
F0 52 00 5B 31 00 01 5f 00 F7    | BG CRUNCH
F0 52 00 5B 31 00 01 60 00 F7    | HW STACK
F0 52 00 5B 31 00 01 61 00 F7    | TANGERINE
F0 52 00 5B 31 00 01 62 00 F7    | MS CRUNCH
F0 52 00 5B 31 00 01 63 00 F7    | MS DRIVE
F0 52 00 5B 31 00 01 64 00 F7    | BG DRIVE
F0 52 00 5B 31 00 01 65 00 F7    | DZ DRIVE
F0 52 00 5B 31 00 01 66 00 F7    | TW ROCK
F0 52 00 5B 31 00 01 67 00 F7    | MATCH30
F0 52 00 5B 31 00 01 68 00 F7    | FD VIBRO
F0 52 00 5B 31 00 01 69 00 F7    | HD Reverb
F0 52 00 5B 31 00 01 6a 00 F7    | Flanger
F0 52 00 5B 31 00 01 6b 00 F7    | THRU
F0 52 00 5B 31 00 01 6c 00 F7    | TONE CITY
F0 52 00 5B 31 00 01 6d 00 F7    | B-BREAKER
F0 52 00 5B 31 00 01 6e 00 F7    | BGN DRV
F0 52 00 5B 31 00 01 6f 00 F7    | DELUXE-R
F0 52 00 5B 31 00 01 70 00 F7    | ALIEN
F0 52 00 5B 31 00 01 71 00 F7    | REVO1
F0 52 00 5B 31 00 01 72 00 F7    | CAR DRIVE
F0 52 00 5B 31 00 01 73 00 F7    | Exciter
F0 52 00 5B 31 00 01 74 00 F7    | AUTOPAN
F0 52 00 5B 31 00 01 75 00 F7    | Duo-Trem
F0 52 00 5B 31 00 01 76 00 F7    | f Cycle
F0 52 00 5B 31 00 01 77 00 F7    | SLOW FILTER
F0 52 00 5B 31 00 01 78 00 F7    | StereoCmp no image
F0 52 00 5B 31 00 01 79 00 F7    | SteroEQ no image
F0 52 00 5B 31 00 01 7a 00 F7    | WAH100
F0 52 00 5B 31 00 01 7b 00 F7    | RotoCloset
F0 52 00 5B 31 00 01 7c 00 F7    | THRU
F0 52 00 5B 31 00 01 7d 00 F7    | CrossDLY no image -- also seemed to start tap?
F0 52 00 5B 31 00 01 7e 00 F7    | THRU
F0 52 00 5B 31 00 01 7f 00 F7    | THRU
F0 52 00 5B 31 00 01 00 01 F7    | THRU
F0 52 00 5B 31 00 01 01 01 F7    | SawFiler
F0 52 00 5B 31 00 01 02 01 F7    | Psych-PDL
F0 52 00 5B 31 00 01 03 01 F7    | VibroPDL
F0 52 00 5B 31 00 01 04 01 F7    | Thru
F0 52 00 5B 31 00 01 05 01 F7    | SpctrmBst
F0 52 00 5B 31 00 01 06 01 F7    | HFM Fltlay
F0 52 00 5B 31 00 01 07 01 F7    | OPT COMP
F0 52 00 5B 31 00 01 08 01 F7    | 160 Comp
F0 52 00 5B 31 00 01 09 01 F7    | Zoom Syn
F0 52 00 5B 31 00 01 0a 01 F7    | Corn Freak
F0 52 00 5B 31 00 01 0b 01 F7    | Enigma
F0 52 00 5B 31 00 01 0c 01 F7    | MS 1958
F0 52 00 5B 31 00 01 0d 01 F7    | VX JMI
F0 52 00 5B 31 00 01 0e 01 F7    | Mojo Roller
F0 52 00 5B 31 00 01 0f 01 F7    | THRU
F0 52 00 5B 31 00 01 10 01 F7    | GtrMixer
F0 52 00 5B 31 00 01 11 01 F7    | AfterBurn
F0 52 00 5B 31 00 01 12 01 F7    | THRU
F0 52 00 5B 31 00 01 13 01 F7    | THRU
F0 52 00 5B 31 00 01 14 01 F7    | Granular
F0 52 00 5B 31 00 01 15 01 F7    | THRU
F0 52 00 5B 31 00 01 16 01 F7    | THRU
F0 52 00 5B 31 00 01 17 01 F7    | THRU
F0 52 00 5B 31 00 01 18 01 F7    | THRU
F0 52 00 5B 31 00 01 19 01 F7    | Drive Z Delay
F0 52 00 5B 31 00 01 1a 01 F7    | THRU
F0 52 00 5B 31 00 01 1b 01 F7    | DT Slicer
F0 52 00 5B 31 00 01 1c 01 F7    | Granular
F0 52 00 5B 31 00 01 1d 01 F7    | Fuzzmonix
F0 52 00 5B 31 00 01 1e 01 F7    | THRU