# MS-70 CDR Sysex Strings

These are the gratuitous "does useful stuff" strings I have found (either found via R&D but all tested on my MS-70 CDR).


Function  | Sysex String                     | Returns  | Comments
:-------- | :------------------------------- | :------- | :-------------------------------------------------------------------------
Identify  | f0 7e 00 06 01 f7                | f0 7e 00 06 02 52 **61** 00  00 00 **32 2e 31 30** f7  | ****Universal String responds with model ID and firmware version. In this case 2.13
EditorOn  | f0 52 00 61 **50** f7                | | Turn Editor mode on so Zoom pedal spits out some content
EditorOff | f0 52 00 61 **51** f7                | | Turn Editor mode off
PCModeOn  |                 | | Not implemented on MS-70 CDR? Let me know if you find it
PCModeOff |                 | | Not implemented on MS-70 CDR? Let me know if you find it
TunerModeOn | B0 4A 40  | | Dont seem to also need to send EditorOn as per B1On
TunerModeOff | B0 4A 00  | | 
GetMoreData | F0 52 00 61 60 05 00 F7 | whats in buffer | seems to flush the current buffer. Useful for getting clean data 
CurrentBankNumber | f0 52 00 61 33 f7 | i.e. b0 00 00 b0 20 00 c0 00 | Midi CC of the current patch
LoadPatch | C0 ${hexLow} | i.e. C0 15 | hexLow is one less than the physical patch. Patch one is hex 0. Patch 33 is hex 0x20
GetCurrentPatch | F0 52 00 61 29 F7 | F0 52 00 61 28 ... data ... F7 | Returns current patch in raw format. More on this later
GetPatch | F0 52 00 61 09 00 00 ${hexPatch} F7 | f0 52 00 65 08 ... | Returns given patch (value -1 as hex) in raw format
FXM_OnOff | F0 52 00 61 31 (M-1) 00 (00 or 01) 00 F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 8th byte is 0 for off, 1 for on.
FXM_PN | F0 52 00 61 31 ${hexFX} ${hexParam} ${hexValueLow} ${hexValueHigh} F7 | | 6th byte is FX slot 1 - 5 => 0 - 4, 7th byte is parameter + 1, bytes 8 & 9 are low and high bytes of Parameter values

# MS-70 CDR On Probe Sysex Strings

Here I used a command to probe if I get a response from the B1On for a given pattern.

## probeSysex.cmd

Now this is my approach for probing for single PCMode command Sysex strings from the pedal.
I have subsequently learnt that often the Zoom doesnt respond BUT you are changing the patch.
More on that as I write it up - only just found how to detect this myself.

```
pi@raspberrypi:~/Software/ZoomPedalMS70CDR $ more probeSysexCmd.sh 
#!/bin/bash -x

export MIDI_DEV=`amidi -l | grep ZOOM | awk '{print $2}'`
./EditorOn.sh
# no PC mode on a MS-70 CDR?
# ./PCModeOn.sh
for i in {0..127}
do
	fs=`printf "%03d" $i`
	hexSlot=`printf "%02x" $i`
     	probeString="F0 52 00 61 ${hexSlot} F7"
	theFile=p_${hexSlot}_${fs}.bin
       	amidi -p ${MIDI_DEV} -S ${probeString} -r ${theFile} -t 1
	let x=`ls -l ${theFile} | grep -c " 0 "`
       	if [ $x -eq 1 ]
	then
		echo $x
		rm ${theFile}
	fi
	./EditorOn.sh
done
#./PCModeOff.sh
```


The above writes out files of the form p_dec_hex.bin.
Here's the listing from a B1On.

```
pi@raspberrypi:~/Software/ZoomPedalB1ON $ ls -1 p_*
p_01_001.bin
p_04_004.bin
p_05_005.bin
p_07_007.bin
p_0e_014.bin
p_16_022.bin
p_29_041.bin
p_2b_043.bin
p_33_051.bin
p_41_065.bin
```

You could trial, at your own risk, on your Zoom pedal. Change the Device ID.
I have done this on my Zoom B1XFour and G1XFour. Clearly Zoom is adding more commands with the new pedals.
This is positive - better functionality BUT since they do not open it up it is also a little frustrating.
