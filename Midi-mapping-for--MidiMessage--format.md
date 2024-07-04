Here's the format for translating the midi message output into the XML <MidiMessage> block.

Status - Data1 - Data2 - Channel - Note


If you have a MIDI message like
`9F    07    7F   16  G -1 Note On`  or ![Midimessages_crop](https://github.com/SillyKeith/StudioOne-LaunchKey-Mini-MK3/assets/28606059/fe5bcf0a-15a4-436b-8390-9d457f7e7310)

It has to be mapped like so:
`<MidiMessage status="#9F" address="#07"/>`

or
`<MidiMessage status="NoteOn" channel="15" address="#07"/>`

90 to 9F are NoteOn messages (see the quick reference card below). The second digit (0..F) is the MIDI channel, so you won't need the channel attribute if you use 9F because the channel is included where "NoteOn" would need it.

Data1 is the address attribute and Data2 is the actual value of the message. In case of a NoteOn message it's the velocity.


![Presonus-Studio-One-suface-XML-cheatsheet](https://github.com/SillyKeith/StudioOne-LaunchKey-Mini-MK3/assets/28606059/14555b1e-987f-42d5-a7d8-7986bc32e25f)

