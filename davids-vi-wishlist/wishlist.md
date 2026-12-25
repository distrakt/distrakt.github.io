
# David's Virtual Instrument Wish List

I love software and virtual instruments! I had a hand in some quite early ones, including a sample player on the Apple //e, and Apple's first software synthesizer shipped in QuickTime 2.0. I get it. The exciting part is waveforms. That's why we're here. This Wish List is, alas, mostly about plumbing. But even the most beautiful fixtures still need excellent plumbing.

## Document MIDI Implementation

Some virtual instruments are firmware-faithful; others are more pragmatic. It's helpful to document the intent and expectations, perhaps like the old Midi Implementation Sheet. Here's a made-up example; yours might have other rows of interest.

__Example Virtual Support Sheet__

| Feature | Original | Virtual / Notes |
| --- | --- | --- |
| Device Modes | Single, Multi, Drumkit | All supported |
| CC Parameter Changes | Most sound parameters, omni/poly/mono |  Sound params only|
| CC Parameter Sends| Knobs did not send CC| Editor knobs send CC |
| Sysex Parameter Changes | Sound params also had sysex equivalents | Supported only on channel 1 |
| Sysex Patch Data | Receive single patch, receive bank, respond to single patch request, respond to bank request | Receive single patch only, does not support request |
| Emulation | | examples: Hardware emulation runs classic or gligli firmware __or__ Handcoded cleanroom based on user manual and lots of coffee __or__ Translated roms to C++ and took it from there |

And... Please do consider emulating the full original sysex request/dump/&c, for maximum compatibility with the original.


## Provide Virtual MIDI Ports...

* When I plug in a modern-ish USB synthesizer, say a Blofeld or a DeepMind, its midi source and destination appear immediately, ready to connect.

* I'd like the Standalone version of a virtual instrument to work the same way! You'd launch the app, and its midi sources and destinations would be ready for action.

* Workarounds:

  * You can create "IAC" virtual buses in Audio MIDI Setup... and you'll need two for each synth, and hook everything up just right, on each laptop you use.

  * In theory a nice AU Host app would solve this, and save your whole virtual setup with a cluster of MIDI cables to connect to. Plogue Bidule looks promising, if a bit overwrought. 

* JUCE

  * Many virtual instruments are built on JUCE. Sadly, that's not a standard feature of its instrument framework.

## The Future Is Now!

* There is a deep, profound beauty in creating a perfect emulation of a beloved classic.

* But I'll offer this suggestion for the modern power we have. I think it won't detract from the spirit of the endeavor.

  * High channel count, high voice count, high multitimbrality count.

  * Sure the original could only do 6 or 8 voices. And respond on one channel in normal mode.

  * Some synths have _partial_ support for this; Matrix-1000's Guitar mode (6 single-voice channels), Kawai K1/K4 and Blofeld have Multi mode.

  * In the modern software world, those limitations are historically interesting, of course, and fun to get just right.

  * But a useful new mode, now possible to add, I feel, would be __"Straight Up 16 Channel Mode"__.

    * Single instance

    * Shared soundbanks

    * Shared output audio. (CC 7/10 to mix)

    * Each of the 16 channels is live, and can receive notes, program change, and expression

    * (There's a corner cases. For example, devices with nonchannelized sysex messages. Fine. Route to channel 1. Judgment call.)

    * Expanded or unlimited polyphony.

  * Workaround: And sure, as a user, you can click up 16 instances or as many as you like... it's true. But there's no reason we shouldn't all enjoy the _convenience_ of modern plumbing.

dvb 2026-12-24
