Welcome to the melanzani wiki!

Find out how to extend melanzani's functionality here.

# Architecture

## From USB device to MIDI output

An implementation of Device (interface located in device.go) manages input events via evdev.
In guitar_device.go, you can find a basic implementation called GuitarDevice. As long as your guitar doesn't have any special buttons or send unusual signals, you will not need to write your own implementation of Device.

The Device converts the button presses to calls to an implementation of Instrument (interface found in instrument.go). This keeps track of the instrument's current state (which button is currently pressed, etc.) and generates musical notes from its current state. The default implementation is SimpleGuitar (guitar.go).

For sound generation, Notes (found in note.go) are sent to a MidiOutput (found in midi_output.go).

## Future

One implementation detail of SimpleGuitar is a huge problem. It only keeps track of the last note played.
On releasing the strum bar or before playing the next note, the MidiOutput is told to stop playing that note.
A better implementation would be a list of all recent notes with timeouts indicating when MIDI should stop playing the note. On strum release, all notes in that list are assigned a timeout (immediate or with some latency), and the "stop-playing-the-previous-before-playing-the-next-note"-hack would be obsolete. Calls for go routines communicating with cannels. Woho!