December 17th-21st

Monday: absent

Tuesday: Yesterday, the mentor Matt reviewed my work on the Function generator board, and suggested a readjustment of the layout to prevent interference between the traces on the board. With I2C and the MiniGen, the possibility of having interference in the audio is high, so the new board arrangement maximized the distance between those traces. Furthermore, Matt suggested that I omit the traces within copper pours because they were unnecessary. I began to implement these changes.

Wednesday: After I changed the layout of my board, I ran into some issues regarding the properties of the copper pours and footprints. Although I had included pins in the regions of the copper pours, they were not electrically connected to the pools. I discovered this was an underlying problem to do with the ‘nets’ in my project. I realized I needed to generate a netlist from my schematic that I could then use in my board to confirm electrical connections.This required creating footprint associations in my schematic, and redoing my schematic to create another global label, and thus another net. 

Thursday: After I implemented these changes, the majority of pins in my copper pours were connected, but there were some still left unconnected. I couldn’t figure out what these pins had in common, except for the fact that they are part of the MiniGen custom symbol. Thus, I decided to redo the symbol in the hopes of resolving the issue, but I have yet to tests whether or not that was successful. 

Friday: We cleaned all of P1 today in preparation for the long break, and had a holiday party to celebrate the end of school and holiday season. 

This is the new layout for the Function Generator Board. 
[[pictures/IMG_6522.jpeg]]