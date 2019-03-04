Feb 25-Mar 1

On Monday and Tuesday, I created a new board, which functions as a bidirectional logic converter. Essentially, the board will convert high voltage to low voltage safely and vise versa so that projects using various boards with different voltage preferences can meet all their needs. I drew up a schematic and PCB layout for the board, and now I just need it to be looked over by a mentor for errors or better placement. I was surprised by how much faster I was creating this board compared to the first board that I made. I suppose that is just a testament to the steep learning curve of using the software.

On Wednesday, I forgot to add capacitors to regulate the chips on the Bidirectional Logic Convertor board, so I altered the layout to make room for the capacitors. I also started a new board (DPEA IO Hat) that will essentially be a smaller version of the Raspberry Pi Multi Interface Board (RPiMB). Using the schematic for the RPiMB, I tried to figure out how to copy portions of schematics and footprints in KiCad, which proved to be very difficult.

On Thursday, I decided to simply make a copy of the entire RPiMB folder and rename it, and then remove the parts of the board I didn’t need. This is a sloppy fix, but apparently there is really no good way to share files between KiCad projects. I spent the period trying to weed out things I didn’t want on the DPEA IO Hat.

On Friday, I started trying to pick apart the schematic and understand what aspects of the board are needed for I2C, SPI, Power, and the logic shifter. After deciphering the RPiMB schematic, I worked on adding the aspects to the DPEA IO Hat schematic that are new. I also started creating footprints so that I can build the PCB. 

Figure 1: The schematic of the Bidirectional Logic Convertor.
[[pictures/IMG_6838.jpg]]
Figure 2: The PCB
[[pictures/IMG_6837.jpg]]
