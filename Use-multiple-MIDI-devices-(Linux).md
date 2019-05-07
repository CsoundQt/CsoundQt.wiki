1. Connect your MIDI devices and open a terminal window. Type `aconnect -l` to see the client numbers of Midi Through and your devices:  
`> aconnect -l`  
`client 0: 'System' [type=kernel]`  
`    0 'Timer           '`  
`    1 'Announce        '`  
`client 14: 'Midi Through' [type=kernel]`  
`    0 'Midi Through Port-0'`  
`client 20: 'Arturia MiniLab mkII' [type=kernel,card=1]`  
`    0 'Arturia MiniLab mkII MIDI 1'`  
`client 24: 'nanoKONTROL2' [type=kernel,card=2]`  
`    0 'nanoKONTROL2 MIDI 1'`  
2. Connect the client numbers of the MIDI devices with the client number of MIDI Through:    
`> aconnect 20 14  `    
`> aconnect 24 14  `    
3. In CsoundQt > Configure > Run under _MIDI input interface_ select _Midi Through_.