# Currently known PreSonus StudioOne _options_ for various _surface.XML_ control types
The below is a table of available options for various XML elements. For example,
```XML
<Control name="padLEDColor[1]" type="rgb" options="transmit fastupdate">
<Control name="encoderA[0]" title="1" options="receive public" type="relative">
<Strip name="knob[0]"><Value control="knob[0]" param="value" options="above"/></Strip>
<MidiMessage status="#B0" address="#14" options="complement plain"/>
<Radio control="setup" param="padMode" value="$SETUP_MODE" options="toggle" offvalue="$RESTORE_PLAY_MODE"/>
```



Options:

**Name**|**XML_element_name**    |**Description**
:-----|:-----|:-----
toggle|Radio, Toggle,|This turns a control ON or OFF
latching|Radio, Toggle|toggles a control ON or OFF when pressed
nonlatching|Radio, Toggle|a momentary toggle that is ON \_while pressed\_ and OFF \_when not pressed\_
 | | 
receive|Control|Allows a control to receive messages
transmit|Control|Allows a control to transmit messages
nofeedback|Control|Don't wait for feedback
public|Control|Makes this control visible in Studio One
fastupdate|Control|Do this fast
pageable|Control|Allows a control to be pageable into multiple banks etc
 | | 
above|Value, Relative|_Unknown what this does_
 | | 
signed|MidiMessage|The midi value is signed / sign magnitude
plain|MidiMessage|The midi value is an unsigned integer
reversed|MidiMessage|The midi value is reversed
complement|MidiMessage|The midi value is two’s complement
msblsb|MidiMessage|Stands for MSB/LSB which lets you use 2x 7bit MIDI values for controls
through|MidiMessage|Send the message through
 | | 
autorepeat|Command|Allows you to hold a button and make a command repeat, like sending an "up" navigation command over and over while held

When you want to trigger commands with notes, use the NoteOn (or NoteOff) status for the MidiMessage element. For the address use the HEX version of the MIDI note number you want to use.

Like this for Controls

```XML
<Controls>
      <Control name="toolbNextTool" title="Next Tool" type="trigger" options="receive public">
        <MidiMessage status="NoteOn" channel="0" address="#[HEX Note nr.]" />
      </Control>
      <Control name="toolbPreviousTool" title="Previous Tool" type="trigger" options="receive public">
         <MidiMessage status="NoteOn" channel="0" address="#[HEX Note nr.]" />
      </Control>
</Controls>
```

and this for the Mappings
```XML
<Mappings>
   <Global>
         <Command control="toolbNextTool" command.category="Toolbar" command.name="Next Tool" />
         <Command control="toolbPreviousTool" command.category="Toolbar" command.name="Previous Tool" />
   </Global>
</Mappings>
```

