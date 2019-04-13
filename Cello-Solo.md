# Solo Cello Control via MIDI Keyboard Controller

1. There are 4 strings and 5 fingers.
2. A cello is a solo instrument
3. A keyboard has more keys than there are strings
4. When a key is down, does that mean bowing or string->board?
    * Probably string->board.
    * It could mean "plucked"
        * If the velocity is high-enough?

5. When the pedal is down, does that mean bowing?  yes. But on which strings?
6. Does it matter which string is being played?
    * For string "thickness" sound, maybe not.
    * For portamento, maybe yes.
    * If a transition is "natural"
        * On same string? Glissando slide to new note
        * On different string? Portamento...
            * Should ADSR(R) help the note decay on that string or assume lifting the finger mutes the string?
    * If a "chord" is being played, even briefly, are the notes...
        * On same string? Last played wins
        * On different string? Both strings win.


# Ok, what if we added in the Viola/Vilin/Double Bass?

1. Would we increase the number of strings and only "bow" on the strings with keys down?
2. Would we add the number of instruments and only "bow" on the strings with keys down?
