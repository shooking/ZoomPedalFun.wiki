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
GetCurrentPatch | F0 52 00 5B 29 F7 | F0 52 00 5B 28 ... data ... F7 | Returns current patch in raw format. 164 bytes
GetPatch | F0 52 00 5B 09 00 00 ${hexPatch} F7 | f0 52 00 58 08 ... | Returns given patch (value -1 as hex) in raw format. 174 bytes
FXM_OnOff | F0 52 00 5B 31 (M-1) 00 (00 or 01) 00 F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 8th byte is 0 for off, 1 for on.
FXM_ID | F0 52 00 5B 31 (M-1) 01 xx xx F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 8th byte means FX, If we set next two to 00 we set bypass. BUT you have to move off/on to preset to see it. Not sure of other FXIDs yet.
FXM_PN | F0 52 00 5B 31 ${hexFX} ${hexParam} ${hexValueLow} ${hexValueHigh} F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 7th byte is parameter + 1, bytes 8 & 9 are low and high bytes of Parameter values
Tempo Lowest  | F0 52 00 5B 31 0C 02 28 00 F7 | 40 BPM | lowest tempo
Tempo Highest | F0 52 00 5B 31 0C 02 7A 01 F7 |250 BPM | highest tempo

# G5 Patches

There are 297 patches that store the (up to) 9 FX, On/Off state.
3 patches per bank - selected via footswitch 1, 2, 3.
Banks are numbered 1 - 99.

# G5 FXM_ID

Sysex String                     | Comments
:------------------------------- | :-------------------------------------------------------------------------
F0 52 00 5B 31 **00** 01 00 00 F7    | FX slot number - 1. So 00 => FX1
F0 52 00 5B 31 00 **01** 00 00 F7    | FX mode
F0 52 00 5B 31 00 01 **00 00** F7    | FX low, high byte for FX ID. Seems different concept to ZDL/ZD2 formats
F0 52 00 5B 31 00 01 00 00 F7    | M-Filter
F0 52 00 5B 31 00 01 01 00 F7    | TheVibe
F0 52 00 5B 31 00 01 02 00 F7    | Z-Organ
F0 52 00 5B 31 00 01 03 00 F7    | Slicer
