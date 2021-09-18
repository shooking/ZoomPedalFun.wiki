# Welcome to the ZoomPedalFun wiki!

Here we will document the derived Tips and Tricks regarding Midi usage of:
* Zoom B1On (and likely G1On and their X variants)
* Zoom B1XFour and G1XFour

Why these? I have them infront of me on my desk.

If you have an X variant and would like to drop me a line on their Sysex Identity please drop a new Issue and we can collaborate together.

## Aims of this project

To collate a variety of sources about reverse engineering Zoom pedals in one place with a view to create a Raspberry Pi 4 controller for my pedals.

### But why?

I love playing my bass and electric guitars.
I have a lot of Zoom products (the above, a B1 pedal and a Zoom R16).
I used these at a local church to encourage the (then) Youth Band to practice together.

Since I am too old to be a Youth Leader I put my energy into reverse engineering these fascinating pedals as there is a LOT more going on under the hood than Zoom have exposed.
I got into Midi in the early 1980s. 8 Bit computers provided an interesting way to interface into Midi hardware, R.A. Penfold had published a lot of books on electronics (I still have them) and Dave Smith, who gave us Midi, wanted it to be open to replace all the Control Voltages / non-standard synthesizer connections. It was designed to be open. It was MANDATED that Sysex is published.

## What makes you think this can be done?

A few years ago I got an AKAI Miniak. Love that synth. They didnt publish their Sysex. I reverse engineered all but the Multi and published decoders on my Source Forge [MiniakTools](https://sourceforge.net/projects/miniaktools/) site.

I then got into [Ctrlr](https://github.com/RomanKubiak/ctrlr) and ported this to the Raspberry Pi3 and later to the [Build Ctrlr on Pi4](https://www.youtube.com/watch?v=aUWCsPiz1Og&t=18s).

### Sure on a synth ... how about on a Zoom pedal?

Well I got some Zoom pedals to replace my ageing [B1 Pedal](https://www.youtube.com/watch?v=e0PmgOGIxHE&t=138s). You can find a variety of videos on my channel regarding fun with Zoom pedals.

I had the idea "what if I created a Ctrlr Panel for controlling a Zoom Pedal?". One with a large touchscreen. The [initial prototype](https://www.youtube.com/watch?v=XWmQfK9QzJk) can be found here. As I experimented I came across a variety of prior work on a variety of Zoom pedals.

## OK so this looks promising ... where are you with the project?

Documenting the findings is the first part. I would love you to join in the fun. Released via Creative Commons you are free to use and abuse it. I cannot accept any responsibility for anything (good or bad) that might occur if you try some of these tips and tricks. The pedals and a Raspberry Pi4 are sufficiently cheap (about the cost of a decent set of bass strings) that if you brick your pedal it shouldnt be the end of your world. Some folks have reflashed the firmware even when they bricked things - this is beyond my current capability.

I have the code on my local Pi4. In Feb 2021 I created this github, pulled it locally, and am testing / merging code locally then syncing it back to this github. I also put some early code snippets on the descriptions of some of my YouTube videos.

# Prior Work

I also draw you attention to other great works in this area:


(B1ON) zoom Effect Manager: https://www.reddit.com/r/zoommultistomp/comments/jcjk04/new_zoom_effect_manager_111/

Barsik-Barbosik Zoom Firmware Editor: https://github.com/Barsik-Barbosik/Zoom-Firmware-Editor

Mungewell's Zoom-zt2: https://github.com/mungewell/zoom-zt2

G200kg: https://github.com/g200kg/zoom-ms-utility

SysExTones g1on: https://github.com/SysExTones/g1on

SrMouraSilva: https://github.com/PedalController/PiPedalController

ZDownload: https://github.com/fuzboxz/zdownload

Zoom-dev midi docs: https://github.com/zoom-dev/MIDIDocs

PhilDaThrill: https://github.com/PhilDaThrill/MultistompMidi

Decent editors:

ToneLib: https://tonelib.net/

Offical pages:

Zoom: https://www.zoom.co.jp/products/effects-preamps/guitar

# RECOMMENDED HARDWARE

You will likely need a Windows PC or Mac for some activities.
But this is only if you want to brew everything yourself.

Most of my experiments require a Raspberry Pi 4 (3 would probably do).
A Linux box would also likely work.
A Linux box under a VM does not work so well - the USB passthru confuses the device names.

## Why the Pi?
* It is cheap, so should not be too great an entry barrier.
* It has GPIO pins should we want to create external controls.
* It is near silent, small and supports a range of touchscreens.
* I ported Ctrlr to run on it - so it becomes a viable controller platform.
* I would have used Andrid tablets but I never found these to be as versatile.
* It supports a range of programming toolchains.
* I love Linux type OS's.
* I try to be inclusive - teach from 1st principles. If you dont understand what I say/type then ask. I will try to be clearer. And between us we will learn more.
* etc etc.

## What Languages will you use?

Initially Bash scripts. Because all the main Linux's have this.
And learning bash is a decent skill in any case.

For reverse engineering I tend to use Python and WireShark/PCAP.
MidiOX can be useful on a Windows box.

I will also be using C/C++ for some activities just because it is so quick.

For Ctrlr we are forced (not in a bad way) to use Lua.

## What do you want to get out of this Steve?

To share some useful tips and tricks with fellow musicians about how cool these Zoom pedals are.
I am not affiliated with Zoom, nor sponsored. Ideally if they would open up their Sysex (as per Dave Smith's original aim for Midi) that would be cool - it would save me a ton of time.
And it would create new markets for their products. So it you like this is a small amount of pressure to respectfully ask Zoom to be more transparent.

As it stands their products are generally exceptional value for money and for sure
 I would buy again from them if my pedal broke. And probably even if it doesnt break (we all know about GAS ...).

It would be cool to meet and collaborate with like minded people across our planet.
I open this NOT as a collaborative spin-off from Mungewell work (we discussed collaboration models - new git was the consensus).
He prefers to keep C++ away from his work - no problems. And you see I added some content to his issue page but I wanted to collate them in a Wiki. Most folks will likely want a free end product. Some will want to read and create their own. Others will like to get their hands dirty in low level USB decoding!
And we both stand on the shoulders of Barsik.

Also this sort of work stops me going stir crazy during lockdown. I hope anyone 
reading is doing ok.
If you need some stress release - break out your bass, guitar or even synth with
 one of these Zoom pedals.
It opens a lot of creative energy.

Thanks and looking forward to working with you.
Steve, Feb 2021.