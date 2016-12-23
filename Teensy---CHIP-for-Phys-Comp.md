# Introduction
There are several ways to get sensors (buttons, knobs, etc.) into the CHIP.  [This wiki page](https://github.com/cmuartfab/chip-party/wiki/Physical-Computing-on-CHIP) documents some of those ways. One of the easiest and fastest ways it to connect a micro-controller to the CHIP with USB, and make the micro-controller act as a MIDI device.  Teensy micro-controllers can do that very well.

# Installation

1. Put together this circuit with a Teensy LC:
![Teensy Breadbaord](https://github.com/cmuartfab/chip-party/raw/master/Teensy-MIDI/Arduino%20Sketch/teensy-midi-breadboard.jpg)

2. Put [this Arduino sketch](https://github.com/cmuartfab/chip-party/blob/master/Teensy-MIDI/Arduino%20Sketch/TeensyLC_MIDI_Test.ino) on the Teensy LC:


3. Use [this Max patch](https://github.com/cmuartfab/chip-party/blob/master/Teensy-MIDI/Max%20Patch/TeensyLC_MIDI_test.maxpat) to test:
![Max-Midi-Teensy-Test](https://github.com/cmuartfab/chip-party/raw/master/Teensy-MIDI/Max%20Patch/max-patch-for-testing-teensy-midi.png)

