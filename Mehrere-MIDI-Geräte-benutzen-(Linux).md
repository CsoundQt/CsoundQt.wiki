1. MIDI Geräte anschließen und ein Terminalfenster öffnen. Im Terminal den Befehl `aconnect -l` ausführen:  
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
2. Die Client-Nummern der MIDI Geräte mit der Client-Nummer von _MIDI Through_ verbinden:  
`> aconnect 20 14  `  
`> aconnect 24 14  `  
3. In CsoundQt > Configure > Run unter _MIDI input interface_ das Modul _Midi Through_ auswählen.
