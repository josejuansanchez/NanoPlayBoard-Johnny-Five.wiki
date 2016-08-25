* [The Hairless MIDI to Serial Bridge](http://projectgus.github.io/hairless-midiserial/).
* [MIDI Monitor](https://www.snoize.com/MIDIMonitor/) is an app to display MIDI signals going in and out of your Mac.
* [Arduino. MIDI Note Player](https://www.arduino.cc/en/Tutorial/Midi)
* [LAB: MIDI output using an Arduino](https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-midi-output-using-an-arduino/).
* [HIDUINO](http://www.dimitridiakopoulos.com/hiduino.html)
* https://github.com/ddiakopoulos/hiduino

### Android
* https://github.com/googlesamples/android-MidiSynth

### Quick Start (OS X)
1. [Follow the `Getting Started`section (Hairless MIDI)](http://projectgus.github.io/hairless-midiserial/).
2. Enable the `IAC` virtual MIDI port.
  * Open the OS X built-in `Audio MIDI Setup` application (under Applications->Utilities.)
  * Choose `Show MIDI Window` from the Window menu.
  * Double-click the `IAC Driver` in the MIDI window.
  * Check the `Device is online` box in the dialog that appears.
  * Go back to Hairless MIDI<->Serial and there should be a new `IAC Bus` option in the dropdown. The other MIDI program should also see the IAC bus option.
3. Open `GarageBand`and have fun! :)