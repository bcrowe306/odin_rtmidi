# RTMidi Odin Bindings
This repository contains bindings for the RTMidi C++ library. The bindings are generated using the [odin-c-bindgen 2.0](https://github.com/karl-zylinski/odin-c-bindgen)


## Dependencies
- [RTMidi](https://github.com/thestk/rtmidi)

## Status
This is a work in progress, so use at your own risk. If you find any issues. Only tested on MacOS, but should work on other platforms. You will need to install the RTMidi library on your platform. More platform support may come in the future. If you find any issues, please open an issue on the GitHub repository, or submit a pull request with a fix. I will try to respond to issues and pull requests as quickly as possible.


Example usage:

```odin
package main

import "rtmidi"

main :: proc() {

	// Create a new RTMidiOut instance
	rtMidiOut := rtmidi.out_create_default()
	
	// Get the number of available MIDI output devices
	midiDevices := rtmidi.get_port_count(rtMidiOut)

	// Loop through the available MIDI output devices and print their names
	bufLen : i32
	for i in 0..<midiDevices {

		// rtMidi doesn't allocate so first get length of buffer for cstring, then fill cstring with.
		rtmidi.get_port_name(rtMidiOut, i, nil, &bufLen)
		buf := make([]u8, bufLen)
		portName := cast(cstring)(&buf[0])
		rtmidi.get_port_name(rtMidiOut, i, portName, &bufLen)
		fmt.println("MIDI Device: ", portName)
		delete(buf)
	}
	
}
```
