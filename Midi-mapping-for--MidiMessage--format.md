Here's the format for translating the midi message output into the XML <MidiMessage> block.

Status - Data1 - Data2 - Channel - Note


If you have a MIDI message like
`9F    07    7F   16  G -1 Note On`

It has to be mapped like so:
`<MidiMessage status="#9F" address="#07"/>`

or
`<MidiMessage status="NoteOn" channel="15" address="#07"/>`

90 to 9F are NoteOn messages (see the quick reference card . The second digit (0..F) is the MIDI channel, so you probably won't need the channel attribute if you use these values instead of "NoteOn".

Data1 is the address attribute and Data2 is the actual value of the message. In case of a NoteOn message it's the velocity.